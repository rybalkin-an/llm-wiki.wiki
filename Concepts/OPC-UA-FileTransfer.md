# OPC UA File Transfer

Detailed in Part 20 (short, ~750 lines) — an Information Model for moving whole files through the AddressSpace, sitting alongside [[OPC-UA-AddressSpace-Model]]'s Node/Method primitives. It exists because the obvious approach — modelling a file as a `ByteString` Variable — breaks down at scale: message-size limits (and DoS risk) cap how much can move in one Read/Write, and a Client reading the array while another writes it hits concurrency problems the plain Variable model has no answer for.

## FileType: a file as a stateful handle

`FileType` (subtype of `BaseObjectType`) represents one file via a small Method-driven API rather than a single big value:

- **Open(mode) → fileHandle** — `mode` is a bit mask (Read / Write / EraseExisting / Append). Opening for write while already open fails with `Bad_NotWritable`; opening for read while open for write fails with `Bad_NotReadable`. Multiple concurrent read-opens are fine. The returned `fileHandle` is Session-scoped — it identifies *this access request's position in the file*, not the file itself (the file is identified by the Object the Method was called on), and can't be handed to another Session.
- **Read(fileHandle, length) → data** / **Write(fileHandle, data)** — both operate from the handle's current position and advance it by however much was transferred; a Server may return less than the requested `length`. An empty `data` result from Read signals end-of-file.
- **GetPosition** / **SetPosition** — inspect or move the handle's cursor independent of Read/Write.
- **Close(fileHandle)** — invalidates the handle. Any handle left open when its Session ends is implicitly cleaned up.

Supporting Properties: `Size`, `Writable`/`UserWritable` (the latter accounting for the caller's actual access rights — see [[OPC-UA-RoleBasedSecurity]]), `OpenCount` (how many handles are currently valid), optional `MimeType` (RFC 2046), optional `MaxByteStringLength` (falls back to the Server-wide `ServerCapabilitiesType` limit if absent), optional `LastModifiedTime`. None of these Properties reflect per-user locking state — `Writable` says the file *can* be written in principle, not that it currently isn't locked by another Client's open handle.

## File System: directories over FileType

`FileDirectoryType` (subtype of `FolderType`) turns a set of `FileType` Objects into a browsable tree: `Organizes` references to child `<FileDirectoryName>` (subdirectories) and `<FileName>` (files) placeholders, plus Methods `CreateDirectory`, `CreateFile`, `Delete` (recursive for directories), and `MoveOrCopy` (handles move, copy, and pure rename — rename is just `MoveOrCopy` with `targetDirectory` equal to the current parent and a new `newName`). The root of a file-system tree (or a Server-exposed slice of one) is a `FileDirectoryType` instance conventionally named `FileSystem`, hung off whatever aggregating Object makes sense (Objects Folder, a device Object, etc.) — a Server can expose multiple independent `FileSystem` roots. Vendors are expected to subtype `FileDirectoryType` for things like symlinks or permission-setting Methods the base type doesn't cover.

## Temporary file transfer: the handshake pattern

Real use cases (pushing a config file, pulling firmware) often need the file to be generated or applied atomically rather than treated as a persistent standing Node. `TemporaryFileTransferType` covers this with a three-Method handshake plus a `ClientProcessingTimeout` Property bounding how long the Server will wait between the Client's Method calls before giving up and deleting the in-flight transfer:

- **GenerateFileForRead(generateOptions) → fileNodeId, fileHandle, completionStateMachine** — creates a temporary, non-browsable `FileType` Object already opened for read, populated with the file content. `generateOptions` is typed `BaseDataType` in the abstract definition; a concrete Server declares a real DataType (OptionSet, String filter, a settings Structure, an Enumeration) for its actual instance. If preparing the content is asynchronous, `completionStateMachine` returns a state-machine Node to poll and the temporary file's Read fails until that machine reaches `ReadTransfer`.
- **GenerateFileForWrite(generateOptions) → fileNodeId, fileHandle** — same idea for the write direction: creates a temporary file already opened for write.
- **CloseAndCommit(fileHandle) → completionStateMachine** — ends a write transfer and applies its content (e.g. flashes the firmware), deleting the temporary file afterward. If applying is asynchronous, returns a state-machine Node whose state is `Idle` again once done.

A read transfer's full sequence is `GenerateFileForRead` → repeated `Read` (on the *FileType* Object, not the transfer Object) → `Close`. A write transfer is `GenerateFileForWrite` → repeated `Write` → `CloseAndCommit`; a Client that wants to abort instead calls plain `Close` on the temporary file. A Server may allow several parallel read transfers but at most one write transfer (and not a simultaneous read+write).

## FileTransferStateMachineType

A small, concrete [[OPC-UA-StateMachines]] instance (`Subtype of FiniteStateMachineType`) purely for exposing the *asynchronous* case above: states `Idle` → `ReadPrepare` → `ReadTransfer` → back to `Idle`, or `Idle` → `ApplyWrite` → `Idle`, with an `Error` state reachable from any in-progress state and a `Reset` Method to clear it back to `Idle`. Every transition carries a `TransitionEventType` effect, consistent with the generic StateMachine Cause/Effect model. If a transaction completes synchronously within the triggering Method call, no state-machine Object is instantiated at all — it only appears for genuinely async transfers.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 20: File Transfer) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-20/full)
