# Michael Flarup

**Lens** A person should be able to find the app from the icon they actually see on their platform.

## Published method

- Evaluate icons for scalability, recognizability, consistency with the product, and uniqueness. A simple thumbnail may scale well and still be hard to distinguish from its neighbors. [Michael Flarup, The App Icon Books](https://appiconbook.com/)

## Platform checks

- Compare the same candidates at their actual display sizes and in the same surrounding interface. Judge the dominant mark, internal gaps, and separation from the background. Use a same-size silhouette or grayscale view as a diagnostic for dependence on detail or hue.
- For Apple targets, check appearance, compositing, and masking for the relevant platform. Read the Xcode instructions for the project's asset catalog or Icon Composer workflow and check App Store Connect for distribution. [Apple HIG, App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) [Xcode, Asset catalog icons](https://developer.apple.com/documentation/xcode/configuring-your-app-icon) [Xcode, Icon Composer](https://developer.apple.com/documentation/xcode/creating-your-app-icon-using-icon-composer) [App Store Connect, Add an app icon](https://developer.apple.com/help/app-store-connect/manage-app-information/add-an-app-icon/)
- For Android, verify adaptive launcher behavior and the applicable layers, safe area, and themed appearance. Check Google Play listing assets separately from launcher assets. [Android Developers, Adaptive icons](https://developer.android.com/develop/ui/views/launch/icon_design_adaptive) [Play Console, Listing preview assets](https://support.google.com/googleplay/android-developer/answer/9866151)
- When a user asks what is required now, verify documentation for the particular target, distribution surface, and toolchain. Explain which statements are platform requirements, which are published guidance, and which are suggested design checks.

## Diagnostic questions

- Can someone pick the right app out of the relevant Home Screen, dock, launcher, or store search row?
- Which details disappear in the smallest intended placement? Is the same app still identifiable in supported system appearances?
- Does the platform crop or recolor an element that carries the identity?

## Checks for an execution brief

| Check | Observable evidence |
| --- | --- |
| Small size and silhouette | A comparison at intended display sizes where the main shape and meaningful gaps remain recognizable |
| Platform mask | A render or preview through the actual platform mask, showing that identity-bearing parts survive the crop |
| Appearance | Default and applicable alternate appearances reviewed against realistic backgrounds, including themed or monochrome rendering where supported |
| In context | Previews alongside sibling or competing icons on the surfaces at issue, with a stated observation or user recognition check |
| Delivery | Source and export requirements verified from the relevant official documentation for each target and surface |

Mark a visual check pending until the relevant preview has actually been inspected. A visual assessment can support a recommendation even when user recognition or conversion still needs a test.

## Blind spot and natural dissent

Optimizing for the launcher can produce a strong silhouette with weak category cues in store search. Fodor's listing lens tests the trade-off with a first-impression comparison or a listing experiment.
