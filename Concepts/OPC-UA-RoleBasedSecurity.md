# OPC UA Role-Based Security

Detailed in Part 18 (929 lines) — the concrete AddressSpace mechanics behind the Role model [[OPC-UA-Security]] and [[OPC-UA-AddressSpace-Model]] already describe conceptually (well-known Roles, `RolePermissions`, granting Roles at Session creation). This part defines *how* a Server actually configures which Roles get granted to which Session, plus a standard local user-account model.

## RoleSet, RoleType, and Role management Methods

- **`RoleSet`** — a component of `ServerCapabilities` listing every Role the Server supports, pre-populated with the well-known Roles from [[OPC-UA-Security]] (`Anonymous`, `AuthenticatedUser`, `TrustedApplication`, `Observer`, `Operator`, `Engineer`, `Supervisor`, `ConfigureAdmin`, `SecurityAdmin`). `AddRole`/`RemoveRole` let an administrator define custom Roles beyond the standard set — but `Anonymous`, `AuthenticatedUser`, and `TrustedApplication` can never be modified or deleted, since they're the baseline every Server must always be able to grant.
- **`RoleType`** — every Role Object carries the actual grant logic, all of it configuration-sensitive enough that it's readable/writable **only over an encrypted channel by an administrator** (`SecurityAdmin`-equivalent):
  - **`Identities`** — the array of `IdentityMappingRuleType` rules deciding who gets this Role (see below). An empty array (with `CustomConfiguration` not set) means the Role can never be granted at all.
  - **`Applications`/`ApplicationsExclude`** — optionally restrict (or exclude) the Role by the Client's ApplicationInstance Certificate URI — an include-list by default, flippable to an exclude-list. Using this at all forces the Session onto at least a signed channel.
  - **`Endpoints`/`EndpointsExclude`** — same include/exclude pattern, but scoped by which Endpoint (URL + SecurityMode + SecurityPolicy + TransportProfile) the Client connected through — e.g. granting `SecurityAdmin` only to Sessions connecting via `127.0.0.1`, a pattern the earlier `Administrator` role example in [[OPC-UA-AddressSpace-Model]] already hinted at.
  - A Role is only actually granted if **all three** conditions hold: identity matches, application matches (if configured), endpoint matches (if configured) — an AND across all configured dimensions, not an OR.
  - **`CustomConfiguration`** — an escape hatch: a Server that can't implement the standard include/exclude machinery but still wants to expose `RolePermissions` sets this flag and does grant logic its own vendor-specific way.
  - Any add/remove Method call here fires a `RoleMappingRuleChangedAuditEventType`, and **changing a Role's configuration immediately re-evaluates every active Session's grants** — not just new connections.

## IdentityMappingRuleType: the actual matching criteria

Each rule pairs a `criteriaType` with a `criteria` string, giving nine ways to match a Session to a Role:

| criteriaType | criteria means |
|---|---|
| `Anonymous` / `AuthenticatedUser` / `TrustedApplication` | no criteria needed — matches the corresponding baseline case |
| `UserName` | a specific username |
| `Thumbprint` | a specific user Certificate's thumbprint (hex, uppercase, no spaces) |
| `X509Subject` | an ordered, exact-match subject-name pattern (`CN="..."`/`O="..."`/etc., in a fixed field order) — matches either the user's own Certificate or one of its issuers |
| `Application` | the ApplicationUri from the Client's Certificate — for granting a Role based on *application* identity while the user itself connects anonymously |
| `Role` / `GroupId` | pulled from an external Access Token (JWT) — `Role` reads the token's `roles` array, `GroupId` reads its `groups` array, both optionally namespaced by the token issuer (`iss` value + `/`) — this is the concrete mechanic linking [[OPC-UA-DiscoveryAndGlobalServices]]'s Authorization Service network-Roles back onto a specific Server's local Roles. |

This is genuinely the missing piece connecting "an OAuth2 Access Token has role claims" ([[OPC-UA-Mappings]]) to "this specific Node's `RolePermissions` grants Write to Engineer" ([[OPC-UA-AddressSpace-Model]]) — the IdentityMappingRule is the translation table in between.

## User management (local accounts)

A standard API (under `ServerConfiguration` from [[OPC-UA-DiscoveryAndGlobalServices]]) for Servers that manage their own username/password accounts rather than delegating to the OS or an external Authorization Service:
- `AddUser`/`ModifyUser`/`RemoveUser`, gated the same way as Role configuration (encrypted channel, admin rights); `Users` and these Methods are themselves sensitive and admin-only to read/call.
- **`UserConfigurationMask`** per-user flags: `NoDelete`, `Disabled` (behaves as if the user doesn't exist at all for `ActivateSession` — not just "denied"), `NoChangeByUser`, `MustChangePassword`.
- **Forced password change flow**: if `MustChangePassword` is set, `ActivateSession` succeeds but returns `Good_PasswordChangeRequired` and grants **only the `Anonymous` Role** — enough to call `ChangePassword` and nothing else — until the user sets a new password and re-activates the Session to get their real Roles. `ChangePassword` is deliberately reachable by well-known NodeId even for a Session that can't browse to it.
- `PasswordOptionsMask`/`PasswordLength`/`PasswordRestrictions` let a Server advertise its actual password policy (min/max length, required character classes) so a configuration Client can validate before submitting rather than round-tripping on `Bad_OutOfRange`.
- Disabling or removing the user behind the *currently active* Session is explicitly blocked (`Bad_InvalidSelfReference`) — you can't lock yourself out via your own Method call.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 18: Role-Based Security) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-18/full)
