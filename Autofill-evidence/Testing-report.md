# Autofill and Save for iOS

Tested December 17–18, 2026 on Apple silicon with Xcode 27.2 and iOS 27.2 Simulator.

## Results by build

| Build | Scope | Result |
| --- | --- | --- |
| [Proposed change](https://github.com/julvar/ios/commit/699ddd4bd0517953b95f72fc85ada77bcf700d73) on [upstream main](https://github.com/bitwarden/ios/commit/8f611b1a77d2364bd797d4e19c0c8724956c78da) | Focused build and tests | Build succeeded. 88 passed, 3 skipped, 0 failed. |
| [Feature branch](https://github.com/julvar/ios/commit/e7f00a61073c14855abf018b3f3d8eef7660f5f2) with local Safari harness fixes | Safari and mock vault services | Six scenarios passed together. |
| [December build](https://github.com/bitwarden/ios/commit/081eafd8886c4a8b252cf8d306ce7784e5ebd940) with the feature | Safari and a real disposable Bitwarden vault | Website synced. Failed update kept the picker open until explicit fallback. |

The upstream run included 35 passing AutofillHelperTests, 42 passing VaultAutofillListProcessorTests and all 11 AutofillSaveWebsiteTests. Three profile-switcher tests were skipped. The earlier fork had 76 helper and list processor passes, three skips and 11 additional save-website passes. The earlier selection ran no standalone extension tests.

The older fork build encountered a minimum-version gate at sign-in. A December build allowed real vault testing. The upstream patch adds one required argument, `configService: services.configService`, to the URI matcher initializer compared with the recorded feature changes. The live demonstrations were not repeated on that newer base. The eight-file patch excludes the Safari harness and workflow changes.

## Real vault demonstrations

### [Save and sync · 35 seconds](Save-and-sync.mp4)

I chose Demo login in Safari, then **Autofill and Save**. Both fields matched the disposable credentials. I reopened the item in the web vault and verified these two addresses in Edit.

- Original website — `https://original.example.invalid`
- Added website — `http://127.0.0.1:8768/save`

The final frame shows the mobile vault after a manual sync. I checked the web vault separately off camera.

### [Save failure and explicit fill · 44 seconds](Save-failure.mp4)

While the confirmation was open, I renamed a second login in the web vault. Choosing **Autofill and Save** with the older revision produced an error over the open picker with **Cancel** and **Autofill Only**. The login form remained empty until I chose **Autofill Only**. Both values eventually matched. I reopened the web item and verified that the new name remained and the only website was `https://failure.example.invalid`.

The recordings omit unlocking and shorten waits. The loopback test page never submitted the form. It checked both fields locally on input, change and visibility events and a 200 ms timer. The [form-state log](Form-states.csv) contains only local timestamps and state labels.

**Timing caveat.** During the failure recording the page reported empty at 22:33:41.111, partial at 22:33:41.335 after the choice, and a match at 22:34:41.017. A build was running concurrently. The cause of the delay is unknown. An earlier live run went from partial to match in 0.44 seconds. The success recording also showed a transient partial state during fill. These observations measure field updates, not server latency.

## Automated Safari scenarios

One iPhone 18 Pro simulator run took 5 min 5 s in XCTest and 5 min 44 s for the command. These tests used Safari with mock vault services. Cloud sync was checked separately.

| Scenario | Observed behavior | Time |
| --- | --- | --- |
| Autofill Only | Fills without saving | 104.23 s |
| Cancel | No save or fill | 35.84 s |
| Read-only login | Fills without a save prompt | 28.75 s |
| Save and select again | Save precedes fill and the next selection matches | 61.69 s |
| Cancel after error | No fill | 41.29 s |
| Autofill Only after error | Picker waits for an explicit choice | 33.19 s |

## Remaining checks

Physical iPhone, VoiceOver and larger text testing remain open. The [confirmation](Confirmation.png) displays the host, while the saved URI can include a path or query. Maintainer guidance on limiting saved addresses to the origin would be welcome. The [error alert](Failure.png) replaces the confirmation and leaves the picker open.
