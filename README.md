# Hybrid Identity Provisioning with Microsoft Entra Cloud Sync

![Separate AD-to-Entra and Entra-to-AD pilot provisioning paths](overview.svg)

[Editable diagram](overview.drawio)

## Business problem

A healthy provisioning agent can still write to the wrong population or fail to create the intended account. An operator needs evidence about which directory owns the change, exactly which objects are included and what reached the destination.

## What was built

Two separately configured paths were exercised. One synchronized selected Active Directory (AD) users to Microsoft Entra ID. A separate pilot provisioned selected cloud users into an AD organizational unit (OU). Each path had its own scope, permissions and acceptance checks. The reverse provisioning evidence is specific to the user-provisioning configuration available in the pilot tenant. Readers with only AD-to-Entra provisioning can complete steps 1–4 and then go directly to closeout.

## Tools used and what they do

| Tool | Role |
| --- | --- |
| Entra admin center | Configures job scope and displays provisioning cycles. |
| Provisioning agent and its service account | Connect the job to AD and perform authorized directory operations. |
| Microsoft Graph | Reads provisioning status and the resulting cloud identity. |
| AD tools and domain controller Security log | Verify the local identity, account state and actor for a directory change. |

## Build your own

1. **Pick one direction.** Use an isolated test directory and a tenant with the provisioning capability required for your chosen direction. Record the authoritative source, expected destination, one included fictional identity and one excluded identity.
2. **Verify the connection and scope.** Confirm that the agent is registered, then read the saved scope back while the job is paused. For AD-to-Entra, check the selected OU on the provisioning job and separately on any password-hash job you intend to test.
3. **Observe one scheduled cycle.** Start with fictional objects, allow the cycle to settle and compare its operations with the target directory. Verify that the intended target exists and that the excluded identity is still absent. If the cycle exported unexpected objects, pause the job and reconcile the affected identities before retrying.
4. **Check account state separately.** For an AD-to-Entra leaver, compare source disablement and the cloud enabled flag before testing a fresh sign-in. Record any session revocation and its timing separately.
5. **Test the reverse pilot independently.** In an environment that supports the chosen cloud-to-AD configuration, verify scope and match the resulting AD object to the source anchor. If export fails, use a fictional user in a dedicated test OU to isolate the failing permission before changing access.
6. **Close the exercise.** Reconcile the objects created by the pilot, remove its temporary permissions and retire its jobs. Check shared agents and pre-existing source objects separately before dismantling dedicated fixtures.

## Diagnose a stalled export

Check agent registration, the job’s saved target connection, and the agent service account’s AD permissions in that order. In the reverse pilot, the portal showed an active agent while the job reported `CredentialsMissing`. After the connection repair, a separate export failure was traced to permission on descendant user objects in the target OU. A successful connection check alone would have missed the second problem.

## Proof it worked

| Observation | Recorded outcome |
| --- | --- |
| AD to Entra | A new OU-scoped configuration completed a scheduled cycle with two user export operations. Both fictional users’ sync timestamps matched the completed cycle, and excluded users remained absent. |
| Cloud to AD | A fictional export initially failed even when requesting a disabled account. Granting the agent service account Reset Password on descendant users of the test OU allowed the export. AD was queried separately to verify the account and anchor. |
| Offboarding | AD disablement reached Entra. An early browser session still reached My Apps. A later fresh sign-in was denied after session revocation. The exercise could not isolate the effects of propagation and revocation. |

## Cloud Sync scope incident and containment

A scheduled AD-to-Entra pilot exported objects outside the intended test population. The filter settings looked correct when read back. The first scheduled cycle showed that the effective scope was broader.

1. **Contain the export.** The operator paused the affected job, preserved the cycle and audit records, and removed the temporary directory permission. A comparison against the saved permissions confirmed restoration.
2. **Measure the impact.** The cycle recorded **67 export operations**. Directory audits identified **27 newly created users and 19 newly created groups**. Membership changes also appeared in the audit, so counting operations alone would have overstated the number of new identities.
3. **Reconcile the cloud objects.** The team checked the exact object IDs and verified that all 46 unintended objects were absent from the active cloud directory afterward. All 27 users appeared in Deleted items. The 19 groups did not appear there, so the owner reviewed that recovery limitation before authorizing their removal. The corresponding AD source objects were preserved.
4. **Prove the replacement scope.** A separate configuration completed a scheduled cycle for the two intended test users. Excluded users remained absent. This paired check showed both who should synchronize and who should stay out.

For a pilot, record the expected identities and exclusions before enabling the schedule. Compare the first scheduled export with that list before expanding scope.

Password-hash synchronization requires separate permissions from object provisioning.

## Closeout

The AD-to-Entra exercise jobs and dedicated fixtures were retired. The separate cloud-to-AD employee pilot was recorded as paused after verification. These are historical outcomes for distinct configurations.
