# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [1.5.8](https://github.com/DevilPepper/game-mods/compare/v1.5.7...v1.5.8) (2023-12-31)


### Bug Fixes

* update addresses ([de68e66](https://github.com/DevilPepper/game-mods/commit/de68e660db7700f55cc0f225f146b5478da2b617))

## [1.5.0](https://github.com/SupaStuff/game-mods/compare/v1.4.6...v1.5.0) (2022-09-04)


### Features

* add chat util class and use it to send system messages about plugin reloads ([38d3ab0](https://github.com/SupaStuff/game-mods/commit/38d3ab083136815a89d931503e1be5d4c2565f69))


### Bug Fixes

* fail to copy quieter ([2cfadff](https://github.com/SupaStuff/game-mods/commit/2cfadff919a4beac4c8cfa53e6651728bb13a41c))
* make updateAddresses a module to prevent unnecessary rebuilds ([6d3e0f4](https://github.com/SupaStuff/game-mods/commit/6d3e0f42984983d347d10d74c268f7a6414d0ae4))
* toggle HUD only on isActive change ([f6f0d04](https://github.com/SupaStuff/game-mods/commit/f6f0d04c008645fa508125a51af2e2d5062a8477))

### [1.4.5](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.4.4...v1.4.5) (2021-06-29)


### Bug Fixes

* **widget:** add design mode details and use static resources provided by HunterPie ([eba3b43](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/eba3b43e78219a974d8b30ee3611d6aebb0eca15))
* **widget:** override ScaleWidget() to allow resizing ([3c1985f](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/3c1985fe6607dec54672ff13be939f2946177fed))

### [1.4.4](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.4.3...v1.4.4) (2021-05-28)


### Bug Fixes

* **deps:** add missing dependencies list ([448f437](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/448f437989b7227c19d2266c0525315da5ed2a38))

### [1.4.3](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.4.2...v1.4.3) (2021-05-17)


### Bug Fixes

* **settings:** refresh overlay on saved settings ([8cd667f](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/8cd667f7d06d27544d05bf3b958c79c57111184f))

### [1.4.2](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.4.1...v1.4.2) (2021-05-17)


### Bug Fixes

* **init:** don't refresh on init because one of the events will fire and then we can properly refresh ([f21f1b2](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/f21f1b243dc0c4396e1eecf6a03aa06d69536f4c))
* **overlay:** refresh displayed counts correctly ([fdfcc8e](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/fdfcc8ec96c8015d574374a042cb8ba3c78b079b))
* **refresh:** update on inventory(pouch) update ([839b962](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/839b962a11d4f500cea76b0b85f15a6112097085))

## [1.4.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.3.0...v1.4.0) (2021-05-16)


### Features

* **tracker:** track craftable items ([1d54d15](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/1d54d15b790eddd6a0ed62bf3ac1c6560e456ac8))

## [1.3.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.2.2...v1.3.0) (2021-05-16)


### Features

* **pouch:** read in amounts from pouch ([ae7507e](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/ae7507ee280bd1c67246d4399a6a70b0716dcdef))
* **tracking:** enable the sliders for track box and pouch and display numbers appropriately ([4a20081](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/4a20081664a4364143977cf7b6ac5027f18c063b))
* **UI:** add box, pouch, and craftable parts to progress bars ([368b8f0](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/368b8f0d95627351be934bcc3330e26abd4445ab))
* **UI:** move progress bar to a separate line and make widget have transparent background ([f40ce81](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/f40ce812426b871414c737c96b59162fa7110a3a))

### [1.2.2](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.2.1...v1.2.2) (2021-05-15)


### Features

* **settings:** make list drag and droppable ([169fa44](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/169fa44ac2b60be60ec5d7e4aa3d291dac35998c))

### [1.2.1](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.2.0...v1.2.1) (2021-05-14)


### Bug Fixes

* **release:** add dependency dlls to the release ([61c2479](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/61c24792a56ac97be19157266db89da8278c52c4))

## [1.2.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.1.2...v1.2.0) (2021-05-14)


### Features

* **#26 TrackingTabs:** enable tracking lists in all tabs by adding a filter to the list that filters based on whether InVillage is true ([61ace7d](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/61ace7d6d67b8d4120d95ad0ffa4cc6932cb7e50)), closes [#26](https://github.com/Stuff-Mods/MHWItemBoxTracker/issues/26)

### [1.1.2](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.1.1...v1.1.2) (2021-05-09)


### Bug Fixes

* **settings:** fix NullReferenceException by checking that GMD is loaded and ask user to launch game if they try to search without GMD ([dea48df](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/dea48df758acc550f430deed32d0048e8a0cd1eb))

## [1.1.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v1.0.0...v1.1.0) (2021-05-07)

> Note: [v1.1.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/releases/tag/v1.1.0)
> is the last release packed with a JSON schema because it's no longer needed.

### Features

* **AutoSuggestBox:** add escape key logic ([1915684](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/1915684268224c50723d4acaa4a1f52edb43146b))
* **AutoSuggestBox:** use RelayCommands to enable key bindings for Up, Down, and Enter ([d74e568](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/d74e568c3f231759e8811ca8b503b940be344e50))
* **buttons:** create MinimalButton style for buttons and add logic to all the buttons ([e13a13e](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/e13a13e72d59bedf9f35115d31c9525cfbbb04b0))
* **config:** persist config and load it on start up ([9b59306](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/9b59306ccd124054f6e76a8edc55fa7ecfceda7d))
* **ConfigService:** add ConfigService to handle save and loading config in a thread safe way ([cd88013](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/cd880131bd6fb4f39fc667f856c9f2b5f76ec3b1))
* **DragAndDropper:** add DragAndDropper higher order component for ListViews ([875e305](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/875e30586437bd6daf26d1875af9115c8d2c5d74))
* **item:** add data template for individual item ([ed29218](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/ed2921886631459278f10d632c858f8b9b02dce5))
* **search:** add generic search box control ([48ea471](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/48ea471b7dea6bdfd1eb4cf17eec979b22993b62))
* **search:** implement items search ([57410c9](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/57410c9040cd46f2a8f0fd083d49aa3cace117dd))
* **SetingsTab:** add up and down buttons and some tooltips ([f1a5dad](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/f1a5dad7e6939ba44dca448f925506e4be75c766))
* **settings:** add view models that implement INotifyPropertyChanged... 1:1 match with existing POCOs ([26b4002](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/26b40023bc3deca52b431a98567a380d96719d88))
* **settings:** mock up the basic layout ([8376516](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/83765164943d806b9092ffa63591d039a81fd527))
* **SettingsTab:** add AutoSuggestBox event handlers ([81bb665](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/81bb6655bee6b19488c852d9fe6d102cf967e065))
* **tooltip:** add description to tooltip and display ItemId as hexadecimal ([fb7b734](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/fb7b7343c040af9e6a868f40913afe731bb32734))


### Bug Fixes

* **NotifyPropertyChanged:** fix bug where setting viewmodel props for VMs not in the UI throws NPE ([1083e3f](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/1083e3f8e3d6c1fd914c1c5bcf7a20a5a241d657))

## [1.0.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.3.0...v1.0.0) (2021-05-01)

## [0.3.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.25...v0.3.0) (2021-05-01)


### ⚠ BREAKING CHANGES

* **settings:** settings.json has a different format than before. You shouldn't have to do anything. For the forseeable future, ItemBoxTracker will convert your old settings to the new one by copying your list into the Always config

Note: these new options are not in use yet, but they will be soon and there will be a settings menu exposed in HunterPie that you can use to configure them

### Features

* **settings:** create new settings classes to support up comming features ([194fdf8](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/194fdf8549830c518ba0b7ce1551c727d03df9c1))
* **settings:** try loading new config or fallback on deprecated config and convert to new one ([cb4273e](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/cb4273e57417d7640419c62690f7b841d40f8376))


### Bug Fixes

* only load item box in event handlers ([4862c65](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/4862c65240b767b5fa4500ad3ef0eec20993d01f))

### [0.2.23](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.22...v0.2.23) (2021-04-30)


### Features

* **settings:** add settings UI with dummy controls ([1ef0d61](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/1ef0d616c1232d47ca9805b44dfffcb3f768ed6c))


### Bug Fixes

* **scripts:** use non ambiguous type name instead of ItemBoxTracker to get assembly version ([e8be2e2](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/e8be2e28ec2d017c688b1bbcb9c826a524cfd15a))

### [0.2.20](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.19...v0.2.20) (2021-04-07)


### Bug Fixes

* **warnings:** remove unused FileNotFoundException name and set PlatformTarget to x64 ([b580730](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/b5807300b018a618fa658b881e1f19470bcc80bd))

## [0.2.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.1.2...v0.2.0) (2021-02-01)


### ⚠ BREAKING CHANGES

* renamed project to ItemBoxTracker

### Bug Fixes

* renamed project to ItemBoxTracker ([62278af](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/62278afbfd237ee597ca0dd338de03e93ca49c51))

## [0.1.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.0.16...v0.1.0) (2021-02-01)


### ⚠ BREAKING CHANGES

* Not compatible with previous versions of HunterPie

* fix!(deps): update plugin to be compatible with HunterPie 1.0.5.x ([bd05c07](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/bd05c0765a919bba8437a0300732feb33e9e2635))

### [0.0.7](https://github.com/SupaStuff/MHWItemBoxTracker/compare/v0.0.6...v0.0.7) (2021-01-02)


### Bug Fixes

* remove theme log ([2561b7b](https://github.com/SupaStuff/MHWItemBoxTracker/commit/2561b7be0e7c2a4a8e1ace6b554a1a9becf8bf58))
* remove unnecessary logging ([75583a1](https://github.com/SupaStuff/MHWItemBoxTracker/commit/75583a1cbdd1b620d471b424f0c7c35d8a8ba174))
