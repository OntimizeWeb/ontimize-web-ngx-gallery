## 18.0.0 (2026-12-23)
> [!NOTE]
> First stable release for **Angular 18**. This entry summarizes the changes since version `15.1.2`; the detail of the pre-release `18.0.0-next.0` is kept below.

> [!IMPORTANT]
> This version requires `ontimize-web-ngx` `18.0.0` or higher and contains breaking changes. Read the migration guide of the framework before updating from version 15:
> 👉 [MIGRATION_GUIDE.md](https://github.com/OntimizeWeb/ontimize-web-ngx/blob/18.x.x/MIGRATION_GUIDE.md)

### Features
* **Angular 18**: Migration to Angular 18.2, Angular Material 18.2 and TypeScript 5.5 ([#195](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/pull/195), [#196](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/pull/196), [#197](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/pull/197))
* **standalone**: `GalleryComponent`, `GalleryActionComponent`, `GalleryArrowsComponent`, `GalleryBulletsComponent`, `GalleryImageComponent`, `GalleryPreviewComponent`, `GalleryThumbnailsComponent` and `GalleryImageDirective` are now standalone. `OGalleryModule` is still the entry point of the library: it also registers the gesture configuration used by the swipe options (`HAMMER_GESTURE_CONFIG`, with pinch and rotate disabled).
* **theming**: The `o-gallery-theme` mixin uses the CSS custom properties of the `ontimize-web-ngx` theme (`--o-bg-background`) instead of the Angular Material palette functions, so it follows the light and dark themes of the application. The `$theme` parameter is kept, so `@include o-gallery-theme($theme);` still works.
* **icons**: The icons of the actions, the arrows and the download button are now `mat-icon` elements and use the icon font of the application. The `Material Icons` font is no longer forced in `.o-gallery-icon`.
* **accessibility**:
  * **o-gallery-bullets**: The bullets are buttons with an accessible name, and the active one is marked with `aria-current`.
  * **o-gallery-image**: When the gallery opens the preview on click, the active image can be focused and opened with the Enter key.
  * **o-gallery-preview**: The download link has an accessible name (`aria-label`) and is no longer hidden from assistive technologies.

### Breaking Changes
* **dependencies**: Angular 18.2, Node.js 20 or higher and `ontimize-web-ngx` 18.0.0 or higher are required.

---

## 18.0.0-next.0 (2026-05-07)

> [!NOTE]
> This version requires `ontimize-web-ngx` version `18.0.0-next.0` or higher and Angular `18.2.x`.

### BREAKING CHANGES
* **Angular 18**: Upgraded from Angular 15 to Angular 18. Requires Node.js ≥ 20.
* **Standalone components**: `GalleryComponent`, `GalleryActionComponent`, `GalleryArrowsComponent`, `GalleryBulletsComponent`, `GalleryImageComponent`, `GalleryThumbnailsComponent`, `GalleryPreviewComponent` and `GalleryImageDirective` are now `standalone: true`. The `OGalleryModule` wrapper is kept for backward compatibility (now uses `imports`/`exports` instead of `declarations`).
* **flex-layout removed**: `@angular/flex-layout` peer dependency removed.

### Features
* **Library compilation**: Added `compilationMode: "partial"` to `tsconfig.lib.json` as required for Angular 18 library publishing.
* **Theming M3**: Adopted runtime CSS custom properties from `ontimize-web-ngx` 18 (`--o-bg-*`). The `o-gallery-theme.scss` mixin no longer depends on Angular Material's M2 palette helpers; it emits CSS that follows the active theme via custom properties.
* **Control flow**: Migrated all templates from `*ngIf`/`*ngFor` structural directives to `@if`/`@for` (Angular 17+ control flow syntax).

### Bug Fixes
* **gallery-action**: add `MatIconModule` to component `imports[]` (Angular 18 standalone strict imports required it).
* **gallery-preview**: add `MatIconModule` to component `imports[]`.
* **gallery-thumbnails**: cast `getFileType($any(image))` to support `string | SafeResourceUrl` typed images in template type-checking strict mode.

### DEPENDENCY UPDATES
* **Updated**: `@angular/*` `^15.x` → `^18.2.0`
* **Updated**: `ng-packagr` `^15.x` → `^18.2.0`
* **Updated**: `typescript` `~4.9.x` → `~5.5.4`
* **Updated**: `zone.js` `~0.12.x` → `~0.14.0`
* **Updated**: `@angular-eslint/*` → `^18.0.0`
* **Updated**: `ontimize-web-ngx` → `18.0.0-next.1`
* **Added**: `luxon ^3.4.0`, `@types/luxon ^3.4.0` (transitive peer of `ngx-material-timepicker`)
* **Removed**: `@angular/flex-layout`

---

## 15.1.2 (2024-06-28)
### Bugfixes
Fixed navigation arrows from the main view being shown in the preview view([6f96256](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/6f96256)) Closes [#187](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/187)

## 15.1.1 (2024-06-11)
### Bugfixes
Fixed bug when `gallery-images` is empty and `aspectRatio` is configured ([8f457cf](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/8f457cf)) Closes [#176](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/176)

## 8.3.1 (2024-06-11)
### Bugfixes
Fixed bug when `gallery-images` is empty and `aspectRatio` is configured ([185fd8d](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/185fd8d)) Closes [#176](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/176)

## 15.1.0 (2024-02-21)
> [!NOTE]
> In this version, the features of version [8.3.0](#8302024-02-09) were integrated

## 8.3.0 (2024-02-09)
### Feature
* New property aspectRatio in `gallery-options` and new method `changeAspectRatio`([cc6cf1f](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/cc6cf1f)) Closes [#154](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/154)

## 15.0.0 (2023-11-28)
> Ontimize Web Gallery v15 based in [Angular 15](https://blog.angular.io/angular-v15-is-now-available-df7be7f2f4c8) is now available!!!
### Features
* Merged changes from [8.2.0](#820-2023-11-24)([ba89f16](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/ba89f16)) , [8.2.1](#821-2023-11-24)([ba89f16](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/ba89f16)) and [8.2.2](#822-2023-11-28)([74e73ec](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/74e73ec)) version to 15

### Bug Fixes
Fixed deprecation warning about using / operation ([af62350](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/af62350))

## 8.2.2 (2023-11-28)
### Bug Fixes
* Fixed bug into navigation over main image that does not navigate to the last item ([15ff9e2](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/15ff9e2)) Closes [#142](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/142)

## 8.2.1 (2023-11-24)
### Bug Fixes
* Fixed problem of building distributable package ([5ec9902](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/5ec9902))

## 8.2.0 (2023-11-24)
### Features
* Added the ability to place thumbnails to the **left** or **right** of the main image ([d16c33f](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/d16c33f)) Closes [#128](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/128)
  * New types `ThumbnailsLeft` and `ThumbnailsRight` in `GalleryLayout`
  * New methods `moveThumbnailsTop`, `moveThumbnailsBottom`, `canMoveThumbnailsTop`, `canMoveThumbnailsBottom`, `changeThumbnailsColumns`, `changeThumbnailsRows`
  * Changed arrow styles
  * New file `o-gallery-theme.scss`
    In your application '*app.scss*' file you should add the library theme.

    ```
    @import 'node_modules/ontimize-web-ngx-gallery/o-gallery-theme.scss';
    @include o-gallery-theme($theme);

## 15.0.0-beta.0 (2023-09-29)
### Features
* Migration to Angular 15.
* Migration to Angular Material 15.

    ```
## 8.1.4 (2023-09-13)
### Bug Fixes
Fixed bug using `imageBullets` option since it is showing only one bullet. ([79832b8](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/79832b8)) Closes [#112](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/112)

## 8.1.3 (2023-05-23)
### Bug Fixes
* **gallery-helper-service**: Fixed problem in utility method `getFileType`  ([02327f3](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/02327f3179e9ea15568ca9a3c0198c584ab892f4))

## 8.1.2 (2023-01-09)
### Bug Fixes
* **gallery-helper-service**: Fixed warning when the file source url is relative  ([2a7ffc9](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/2a7ffc9)) Closes [#78](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/78)

## 8.1.1 (2022-09-05)
### Bug Fixes
* **gallery-helper-service**: solved error getting file type ([5185eb1](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/5185eb1)) Closes [#60](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/60)

## 8.1.0 (2022-07-15)
### Features
* **o-gallery**: New methods `changeImageSwipe`, `changeThumbnailsSwipe`,`changePreviewSwipe` ([92ca941](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/92ca941))
### Bug Fixes
* **o-gallery-preview**: Fixed issue that caused the left navigation arrow to be hidden under the menu ([c079cc5](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/c079cc5)) Closes [#24](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/24)
* Solved code smells detected by Sonar ([1a704ba](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/1a704ba)) Closes [#34](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/34)
### BREAKING CHANGES
* **o-gallery-options**:
  * now values ​​of `imageSwipe`, `thumbnailsSwipe`, `previewSwipe` inputs have been replaced by `true` by default ([5c447fa](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/5c447fa)) Closes [#36](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/36)
  * now it is not necessary to add the properties with the default values ([ffea97c](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/ffea97c))

## 8.0.3 (2022-07-07)
### Bug Fixes
* **GalleryImage**: fix image type detection when url contains query parameters ([983376d](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/983376d2b08154fd67eba224289f4f931ad17246)) Closes [#42](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/42)

## 8.0.2 (2021-10-27)
### Features
* **GalleryImage**: performance improvements ([fad3b49](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/fad3b49)) Closes [#25](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/25)

## 8.0.1 (2020-12-15)
### Features
* **GalleryImage**: allow use medium url to show all images ([d50cc6d](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/d50cc6d)) Closes [#4](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/4)

### Bug Fixes
* **o-gallery-preview**
  * Image description only shows capital letters ([616d98a](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/616d98a)) Closes [#3](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/3)
  * Base64 images are not shown in preview ([8ee255f](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/commit/8ee255f)) Closes [#4](https://github.com/OntimizeWeb/ontimize-web-ngx-gallery/issues/3)

## 8.0.0 (2020-08-20)
### DEPENDENCY UPDATES
Updated: updating libraries to use ontimize-web-ngx@8.0.0

## 4.0.0 (2019-09-23)
### Features
* **build:** initial version
