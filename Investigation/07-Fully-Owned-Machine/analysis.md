# Stage 6 - Fully owned machine

With `SYSTEM` in hand the operator stopped looking for a way in and started making the host their own: two new accounts, an administrator, a reset password on the built-in account, and a service that runs the payload at every boot.

## Two accounts created by `SYSTEM`

Windows security event 4720 ("A new account was created") appears twice in the 198-record security log, both on `TEMPEST`:

- `TEMPEST\shuna`, SID `S-1-5-21-349058839-1848105669-1528301110-1002`
- `TEMPEST\shion`, SID `S-1-5-21-349058839-1848105669-1528301110-1003`

Sysmon shows how they were created. Both `net.exe user` command lines run as `NT AUTHORITY\SYSTEM` from `C:\Windows\system32`:

```
"C:\Windows\system32\net.exe" user shuna <password>
"C:\Windows\system32\net.exe" user shion <password>
```

The passwords are in the command lines in the evidence and are not reproduced here. The same process list carries a `net.exe user Administrator` command with a new password, run by the same `SYSTEM` context, so the built-in administrator account was also re-credentialed rather than left alone.

Evidence: [users.accounts.3.png](../../Evidence/07-Fully-Owned-Machine/users.accounts.3.png), [malicious.user.1.png](../../Evidence/07-Fully-Owned-Machine/malicious.user.1.png), [malicious.user.2.png](../../Evidence/07-Fully-Owned-Machine/malicious.user.2.png)

## The new account is made an administrator

One command turns `shion` from an ordinary local account into an administrative one:

```
"C:\Windows\system32\net.exe" localgroup administrators /add shion
```

Run as `NT AUTHORITY\SYSTEM`, from `C:\Windows\system32`. This is the step that matters for the operator's persistence: `shuna` and `shion` are accounts the attacker chose and knows the password to, and at least one of them now sits in the local administrators group. From here the host can be re-entered with legitimate credentials over RDP, SMB or WinRM, without the document, the macro or the tunnel.

Evidence: [command.add.users.4.png](../../Evidence/07-Fully-Owned-Machine/command.add.users.4.png)

## The payload is installed as a service

```
"C:\Windows\system32\sc.exe" \\TEMPEST create TempestUpdate binpath= C:\ProgramData\final.exe start= auto
```

Recorded at `2022-06-20 17:23:54.572`, run as `NT AUTHORITY\SYSTEM`. A service with `start= auto` runs the binary as `SYSTEM` at every boot, and the binary it points at is the same `C:\ProgramData\final.exe` that `spf.exe` escalated to in the previous stage. The name `TempestUpdate` reads like a machine update task.

That gives three separate holds on the host: the Startup-folder archive from stage 2, the accounts from this stage, and now a boot-time service. Removing any one of them leaves the other two.

Evidence: [persistent.technique.5.png](../../Evidence/07-Fully-Owned-Machine/persistent.technique.5.png)

## What this does not show

- No logon events for `shuna` or `shion`, so whether the operator ever used them is not in this repository.
- The passwords set on the new accounts and on `Administrator` are not reproduced, and their strength or reuse is not assessed here.
- No record of lateral movement to another host. Everything in this stage happens on `TEMPEST`.
