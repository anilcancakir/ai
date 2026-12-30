---
name: magic-google-maps
description: "Show places on a Google map with Flutter widgets as marks through MagicMap, move and style it, keep the native key out of git, and test the page on the pretended map."
version: 1.0.0
when_to_use: "Use when code imports package:magic_google_maps, touches MagicMap, MapMark, MagicMapController, MapStyle, MagicGoogleMaps or FakeMagicGoogleMaps, an app needs a map with places on it, or a phone shows a grey map or ends when a map opens."
---

# magic_google_maps

A map with the app's own marks for a Magic app: Google Maps on Android and iOS, and a map drawn in Flutter in tests, on `flutter-tester` and where the config says `pretended`. The page is the same on both.

This skill covers `magic_google_maps` only: no routes, no search of places, no clusters. The position of the device is the `magic-location` skill, the framework the `magic-framework` skill.

## Install

```bash
flutter pub add magic_google_maps
dart run magic:dowel plugin:install magic_google_maps
```

Requires Dart >=3.13 and Flutter >=3.47. The installer writes `lib/config/magic_google_maps.dart`, `MagicGoogleMapsServiceProvider` and, through `maps:install`, the place of the key in the native files.

An Objective-C app delegate is not edited: paste the lines `maps:install` prints into `AppDelegate.m` or `.mm`.

1. The person types the keys: `MAPS_API_KEY=...` in `android/maps.properties` and in `ios/Flutter/Maps.xcconfig`. Git ignores both. Do not ask for a key in chat, and do not write one anywhere else.
2. Run `dart run magic:dowel maps:doctor`. It names what is missing without printing a key.
3. CocoaPods only: the app adds `app_settings: ^7.0.0`, because `magic` needs a podspec.

## Rules

1. Give `MagicMap` a bounded size: it fills what it is given.
2. `position` and `zoom` count at the start only. Move the map with a `MagicMapController`: `moveTo(position, zoom: 16)`, `fit(positions)`. Both work before the map is on the screen, and `fit` with an empty list does nothing. One controller belongs to one map and has nothing to dispose.
3. Pass what covers the map (a sheet, a search bar) as `padding`. The camera's position is the middle of the rest, for the start, `moveTo`, `fit` and `onMoved`.
4. Keep the selected id in the page's state and pass `selected` to the mark; the map holds no selection. A tap on a mark does not move the camera: call `moveTo` when it should.
5. `builder` is drawn into a bitmap once for each look on a Google map. Put everything it draws into `cacheKey` (not `selected`, `size` or the brightness, which count by themselves), so marks that look alike share one. Without a `cacheKey` each id has a bitmap of its own that never changes. It cannot animate, and a tap inside it is a tap on the mark.
6. Name the images a `builder` shows in `images`. The mark is drawn at once and again when they have loaded.
7. Keep `size` tight: what reaches out of it is cut off, and the whole box takes taps. Set `anchor` to `Alignment.bottomCenter` for a pin.
8. `label` is what a screen reader says. Every mark is reachable, also outside the view. Where a list on the page has the same places, pass `excludeFromSemantics: true`.
9. A still map in a card is `interactive: false`; its taps go to the card. A map inside a page that scrolls needs `claimsGestures: true` to take vertical drags.
10. `onMoved` comes once the camera rests somewhere else or turned another way, not on each frame and not for the start. Search the area from `view.bounds` there.
11. Let the brightness follow the app. Use `MapStyle.calm(hidesShops: true)` or colours of your own before you write style JSON; `MapStyle` JSON does not reach the pretended map.
12. The driver `google` throws an `UnsupportedError` on the web and on desktop. Set `MAPS_DRIVER=pretended` there in an env file of its own, never in `.env`, which every build takes along (a release on a phone would show invented streets): copy `.env` to `.env.pretended`, add the line, list it under the assets, pass `envFileName: const String.fromEnvironment('ENV_FILE', defaultValue: '.env')` to `Magic.init` and run with `--dart-define=ENV_FILE=.env.pretended`. Do not choose the driver by hand for tests: `flutter test` and `flutter-tester` take the pretended one themselves.
13. A phone that ends the app at the first map has no key; a grey map with Google's name has a wrong one, a key without the Maps SDK, or a restriction that does not match the app. Run the doctor first, then check the Google Cloud console.

## Testing

A widget test needs nothing: the pretended map is there. Tap a mark with `tester.tap(find.byKey(MapMark.keyOf('a')))`. To assert on the map, call `final maps = MagicGoogleMaps.fake();` before the page is built and `MagicGoogleMaps.unfake()` in `tearDown`. It has `tapMark(id)`, `tapMap(position)`, `marks`, `view`, `moves`, `assertMark(id)`, `assertMarks(ids)`, `assertSelected(id)`, `assertNothingSelected()`, `assertShows(position)`, `assertMoved()` and `assertNotMoved()`. Call `await tester.pumpAndSettle()` after a move: the camera glides.

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:magic_google_maps/magic_google_maps.dart';
import 'package:magic_google_maps/testing.dart';

void main() {
  tearDown(MagicGoogleMaps.unfake);

  testWidgets('a tap names the place', (WidgetTester tester) async {
    final FakeMagicGoogleMaps maps = MagicGoogleMaps.fake();
    final List<String> taps = <String>[];
    const MapPosition harbour = MapPosition(41.0214, 28.9756);
    await tester.pumpWidget(
      Directionality(
        textDirection: TextDirection.ltr,
        child: MagicMap(
          position: harbour,
          marks: const <MapMark>[
            MapMark(id: 'harbour', position: harbour, label: 'Harbour'),
          ],
          onMarkTap: taps.add,
        ),
      ),
    );

    maps.tapMark('harbour');

    expect(taps, <String>['harbour']);
  });
}
```
