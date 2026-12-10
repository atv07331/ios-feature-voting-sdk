# Native iOS feature voting SDK: what Features.Vote costs, which plan fits, and how it compares to FeaturePortal and WishKit

Features.Vote is a Swift package that drops five real SwiftUI screens into an iOS or macOS app: a voting board, feature detail with comments and reactions, a submission form, a changelog, and a kanban roadmap. There is no WebView and no third-party dependency, and setup is one configure call with a project slug instead of an API key. Minimum platforms are iOS 16 and macOS 13, on Swift 5.9 and Xcode 15.

What decides a purchase is everything after that first screen loads: which plan you actually need, what each view replaces in your app, a config API change that breaks tutorials written earlier this year, and the cases where FeaturePortal or WishKit is the better pick.

> **Quick verdict.** One app that needs a public board and a roadmap: Lite, $9/month or $90/year. You want the changelog, a custom domain, team management, and the "Powered by Features.Vote" badge gone: that is Growth at $29/month or $290/year, and most teams that ship in-app release notes land there. There is no free plan, only a 14-day trial without a credit card.
>
> 👉 [See the native Swift SDK and current plans](https://features.vote/sdk/ios?via=productvotes)

## Plans: Lite vs Growth, and where the line actually falls

Features.Vote publishes two tiers, and neither one meters voters, votes or tracked users. That matters more than the sticker price if your app has a large free user base, because per-user feedback pricing gets expensive exactly when the feedback starts being useful.

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| Lite | 1 project; public voting board, public roadmap, email notifications, moderation, basic customization | $9/mo or $90/yr | Monthly or annual | [Check the Lite plan](https://features.vote?via=productvotes) |
| Growth | Unlimited projects; adds analytics, unlimited comments, user segmentation, private boards, changelog, custom domain, team management, badge removal | $29/mo or $290/yr | Monthly or annual | [Check the Growth plan](https://features.vote?via=productvotes) |

Annual billing works out to two months free on both tiers: $90 against $108 paid monthly, $290 against $348.

The jump between tiers is larger than the $20 difference suggests. The changelog, which is the piece most iOS teams want for a "What's New" screen, is listed under Growth, along with comments beyond the basics and removing the badge. A board in a settings tab and nothing else is honest Lite territory. If you plan to publish release notes in-app, budget for Growth from day one rather than upgrading in month two.

## The five views and what each one replaces

Every screen exists twice, once as a SwiftUI view and once as a UIKit view controller, so a UIKit app is not stuck wrapping hosting controllers by hand.

| Screen | SwiftUI | UIKit |
| --- | --- | --- |
| Voting board with filter and sort | `FeaturesVote.VotingBoardView()` | `FeaturesVote.votingBoardViewController` |
| Feature detail with comments and reactions | `FeaturesVote.FeatureDetailView(feature:)` | `FeaturesVote.featureDetailViewController(for:)` |
| Submit a new request | `FeaturesVote.CreateFeatureView()` | `FeaturesVote.createFeatureViewController()` |
| Changelog of shipped releases | `FeaturesVote.ChangelogView()` | `FeaturesVote.changelogViewController` |
| Kanban-style public roadmap | `FeaturesVote.RoadmapView()` | `FeaturesVote.roadmapViewController` |

The detail view is built to be pushed, which means wrapping the board in a `NavigationStack` first. Skip that and taps open nothing, which is the single most common "the SDK is broken" report for this class of library.

Theming goes further than a tint color. `Theme` takes primary, secondary, background, surface and two text colors, plus per-status colors for pending, approved, in progress, done and rejected, a corner radius, and three font slots. Dark mode works without configuration. `Configuration.UI` toggles the status badge, comment count, tags, watermark, pull-to-refresh, description line limit and avatars; `Configuration.Behavior` covers anonymous voting and comments, whether creation requires an email, optimistic updates that revert on failure, and vote/unsubscribe confirmations. `Localization` overrides every user-facing string, down to tab labels and button titles, so a German or Japanese build does not ship English tabs.

👉 [See the changelog widget for iOS and macOS](https://features.vote/sdk/changelog-widget-ios?via=productvotes)

## Install, and the configure call that trips people up

Add the package through Xcode's Add Package Dependencies, then configure once at launch, in the `App` initializer for SwiftUI or `didFinishLaunchingWithOptions` for UIKit, passing the project slug.

The trap is documentation drift. A Features.Vote blog post from June 2026 still shows `FeaturesVote.configure(projectKey: "your_project_key")` and tells you to hunt for a project key in project settings. The current SDK uses `FeaturesVote.configure(with: "your-project-slug")` and states that no API key is required. Paste the older call into a fresh project and it will not compile, which is a confusing first ten minutes when the tutorial looks official. The package version drifted the same way: the marketing page and that blog pin `from: "1.0.0"`, while the repository now shows `from: "2.0.0"`. The macOS minimum has the same split, with the blog saying macOS 12 and both the repository and the SDK page saying macOS 13.

No API key is a real operational difference, not a footnote. There is nothing to leak, rotate, or accidentally commit to a client repo. FeaturePortal requires a key and its own documentation warns against committing it, suggesting environment variables or a git-excluded config file. WishKit requires a key too, though its author argues it can ship inside the binary because it only grants board reads, posts, votes and comments.

## Revenue-weighted voting: `updateUser(spend:)`

Most boards rank by vote count, which puts a hobbyist's wishlist item above the request from the customer paying you $299 a month. Features.Vote lets you attach customer lifetime value and sort by it in the dashboard. The repository's own comment frames the intent: prioritize a request with 2 votes and $299 behind it over one with 7 votes and $0.

swift
FeaturesVote.updateUser(email: "user@example.com")
FeaturesVote.updateUser(spend: 299.0)


Identity is flexible beyond that. `customID` if your backend owns the user IDs, `setToken("your-jwt-token")` for platforms issuing signed sessions, `clearUser()` on logout so the next person on the device does not inherit the previous account. With no user set, the SDK generates an anonymous ID and keeps votes consistent for that device, so a board works before you have built any auth at all.

## Features.Vote vs FeaturePortal vs WishKit

Three native Swift options, three different floors and pricing models. The platform minimum is the row that eliminates options fastest.

|  | Features.Vote | FeaturePortal | WishKit |
| --- | --- | --- | --- |
| Minimum OS | iOS 16, macOS 13 | iOS 17, macOS 14 (macOS needs 1.1.0+) | iOS 16, macOS 13, visionOS 1, watchOS 10, tvOS 17 |
| API key required | No, project slug only | Yes, with a leak warning in the docs | Yes |
| Views included | Board, detail, create, changelog, roadmap | One list view with Requests and Roadmap tabs | One feedback list view |
| Comments | In feature detail | Yes | Premium tier |
| Pricing | Lite $9/mo (1 project); Growth $29/mo (unlimited) | Not published in the SDK docs | Free: 1 project, board, voting, unlimited users; Premium $15/mo or $12.50/mo billed yearly, 2 projects |
| Best for | Apps that want voting, roadmap and changelog from one package | iOS 17+ apps that want a board plus built-in view analytics | Apps on watchOS, tvOS or visionOS, or teams that need a $0 start |

Two details worth knowing before you compare on price alone. FeaturePortal tracks detail-page views automatically but reports the source as `ios` on both iOS and macOS, so Mac traffic gets folded into the iOS number in Analytics. WishKit's free tier is a genuine free plan rather than a trial, which matters if your app is pre-revenue, but comments and user notifications sit behind Premium.

The official Features.Vote page also runs a comparison against Canny and UserVoice, described as based on publicly documented iOS capabilities as of 2026, claiming Canny has no native SwiftUI views and that UserVoice's iOS support is legacy. Treat that as the vendor's characterization rather than a benchmark.

## Who should not use Features.Vote at all

The SDK ships under the Elastic License 2.0. You can use, copy, modify and distribute it, but you may not offer it as a hosted or managed service or as a competing product, and you may not strip the licensing notices. An agency embedding a board in a client's app is fine. A team building a white-label feedback platform on top of this SDK, or reselling board access across tenants, needs a different arrangement or a different product. Read that clause before you architect around the package.

## Picking your plan

Match the plan to the screens you will actually ship, not to the feature list.

You need a board in a settings tab, maybe a roadmap link, one app: **Lite at $9/month**, and annual if you are past the trial. You want the changelog screen driving "What's New" after each release, comments, a custom domain or no badge: **Growth at $29/month**, which is also the tier that removes the project limit. You still support iOS 16 or macOS 13: FeaturePortal is out on platform floor alone. You ship to Apple Watch, Apple TV or Vision Pro: WishKit covers those and Features.Vote does not. You are building a feedback product to resell: the Elastic License rules this SDK out.

Two things to confirm on the pricing page before you enter a card. Check that the tier you are buying includes the changelog and roadmap views you plan to use, since the published breakdown puts the changelog under Growth, and check whether badge removal is part of that same tier. The 14-day trial takes no card, so the cheapest way to settle both questions is to build the board, the changelog and the roadmap into a test target during the trial and watch which screens render.

👉 [Start with the native iOS feedback SDK](https://features.vote?via=productvotes)
