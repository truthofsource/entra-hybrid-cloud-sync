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

## Troubleshooting, scaling and production use

An earlier configuration exported unintended objects. The operator paused the job, reconciled affected identities and verified a replacement configuration with included and excluded users. For broader rollout, review exclusions, monitor unexpected export counts and distinguish export operations from newly created accounts. Use the scheduled cycle to test exclusions. An on-demand operation can bypass the scope being tested. Password-hash synchronization also has separate permission requirements from object provisioning.

## Closeout

The AD-to-Entra exercise jobs and dedicated fixtures were retired. The separate cloud-to-AD employee pilot was recorded as paused after verification. These are historical outcomes for distinct configurations.
