# PhotoTask

A UIKit photo browser on the Picsum API: a paged list with an ad slot every five photos, a detail screen that takes its background colour from the image, and a reachability monitor.

Swift 5 · UIKit · iOS 13 · no third-party dependencies · 2022

## The problem

Three things had to stay in step: pagination, a list that is not purely photos (every sixth row is an ad), and losing the network. Mixing ads into the same array as photos is where index bugs come from, because row 7 is a photo only until an ad is inserted in front of it. And an app that keeps asking the API while offline looks broken rather than offline.

## What I chose and why

**Row mapping instead of a mixed array.** `PhotosViewModel` keeps `photos` and `ads` apart, and the table view asks `photoRow(for:)` / `adRow(for:)` for each `IndexPath`; `numberOfItems` is `photos.count + ads.count`. Each kind of row has one source of truth, and the arithmetic lives in one place instead of being spread over `cellForRowAt`.

**Input and output protocols on the view model.** `PhotosViewModelInputs` and `PhotosViewModelOutputs` are separate protocols and `PhotosViewModelProtocol` composes them. The view controller holds `var viewModel: PhotosViewModelProtocol` and binds closures (`showLoading`, `reloadData`, `failureAlert`, `showPhotoInFullScreen`). The screen never reads the model, so a fake view model satisfies it.

**A generic request layer with one small struct per API.** `APIHandler` declares `makeRequest(from:)` and `parseResponse(data:response:)`; `APILoader<T: APIHandler>` owns `URLSession` and the error mapping; `PhotosAPI` is a short struct that knows the Picsum path and how to parse `[PhotoModel]`. Adding an endpoint means adding a struct, not editing a networking class.

**Reachability changes behaviour, not just an alert.** `Monitor` wraps `NWPathMonitor` and the view model keeps `isconnectedToInternet`; `fetchPhotos` goes to the local path when offline and `fetchMorePhotosIfAvailable` refuses to page while offline.

**Pagination guards.** Paging only happens when the last row is rendered, nothing is already in flight, and the API has not returned an empty page (`didFetchLastPage`).

## What failed, and what I did about it

The repository README has a "Features (in progress)" list because that is where this stopped, and I would rather say so than hide it:

**Caching is stubs.** `storePhotosDataLocally()` and `loadLocalPhotosDataIfExist()` are empty, so the offline branch returns nothing even though the monitor and the branch exist. The store should be a small protocol behind the view model, so the view model can be tested with an in-memory fake.

**The dependency-injection line is commented out.** `PhotosViewModel` builds its own `PhotosViewModelCalling`, so the API cannot be swapped for a fake yet. The `provider` property and the `init` parameter are commented out next to it, which shows where I meant to go.

**Two smells I left in.** `AD_INTERVAL = 6` is the stride including the ad row, so it reads as "every five photos" only if you know that; it should be named for what it is. And `Monitor()` is created inside the view model and never cancelled, so the `cancel()` method that exists is never called.

**The test target is Xcode's template.** No real tests.

What did get finished in the two days: the paged list with ads, the detail screen, and the full-screen image interaction (tap to open, drag down to dismiss), plus app icon and splash screen in the last commit.

## How I know it works

Not with tests, and that is the honest answer. The evidence is the build running against the live Picsum API and the commit history: eleven commits over about 36 hours on 8-9 January 2022, from the network layer to the finished screens. The first tests would go on `photoRow(for:)` / `adRow(for:)`, which are pure functions and the easiest place for an ad-index off-by-one to hide.

## Running it

Open `PhotoTask.xcodeproj` and run. No dependencies, no keys, no setup.
