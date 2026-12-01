# Crave for Ecdysis

A skin catalog screen in Unity. Skins are grouped into collections, one page per collection. A button unlocks a random locked skin on the current page, and the unlocks and the selected skin are saved between sessions.

## Architecture

The screen sits on a small MVP core in [`Assets/Scripts/Core/MVP/`](Assets/Scripts/Core/MVP): a model and a view that share one data type, and a generic presenter that connects them.

```mermaid
flowchart TB
  EP[EntryPoint] -->|creates| PR[MainViewPresenter]
  PR -.->|wires| MD
  PR -.->|wires| VW
  SO[("SkinCollectionSO, SkinSO<br/>assets in Resources")] -->|LoadAll| MD
  SS[SaveSystem] <-->|SkinData.json| MD
  MD["MainViewModel<br/>IModel#lt;MainViewData#gt;"] -->|"OnDataChanged → UpdateView"| VW["MainView<br/>IView#lt;MainViewData#gt;"]
  VW -->|"OnViewClose → SaveData"| MD
  VW --> SVC[SkinViewController]
  SVC --> CC["CatalogController<br/>pages"]
  SVC --> SE["SkinElement × n"]
  SVC -->|OnSkinSelect| OV[SkinOverview]
```

## Design decisions

- **One generic presenter does the wiring.** [`Presenter<TModel, TView, TData>`](Assets/Scripts/Core/MVP/Presenter.cs) requires the model and the view to work on the same `IData` type and connects them in its constructor: `model.OnDataChanged` goes to `view.UpdateView`, and `view.OnViewClose` goes to `model.SaveData`. [`MainViewPresenter`](Assets/Scripts/Views/MainView/MainViewPresenter.cs) only calls `Model.Initialize()`.
  *Why:* a new screen is a model, a view and a data class. The wiring is written once, and a model and a view that disagree on the data type don't compile.

- **Content in ScriptableObjects, progress in JSON.** Skins ([`SkinSO`](Assets/Scripts/SkinData/SkinSO.cs)) and collections ([`SkinCollectionSO`](Assets/Scripts/SkinData/SkinCollectionSO.cs)) are assets that hold the sprite and the default lock state. The save file holds only what the player changes: whether each skin is unlocked and which one is selected. The sprite and the name are `[JsonIgnore]` in [`Skin`](Assets/Scripts/SkinData/Skin.cs), and after loading, `SetDependencies` in [`MainViewData`](Assets/Scripts/Views/MainView/MainViewData.cs) re-attaches each saved skin to its asset.
  *Why:* Unity assets can't be written to JSON, and changing the art never touches a save. The cost: saved skins are matched to assets by position, so reordering, adding or removing skins doesn't work with an existing save.

- **The save helper doesn't know what it saves.** [`SaveSystem.Load<T>`](Assets/Scripts/Core/SaveSystem.cs) takes two hooks: one that builds fresh data on the first run and one that runs after deserializing. [`MainViewModel`](Assets/Scripts/Views/MainView/MainViewModel.cs) passes "build from the assets" and "re-link to the assets".
  *Why:* the helper works for any data type, and the skin-specific rules stay in the model.

- **Save once, when the view closes.** Clicks change the in-memory `Skin` objects that the model and the view share. [`MainView`](Assets/Scripts/Views/MainView/MainView.cs) raises `OnViewClose` from `OnDisable`, and the presenter routes it to `SaveData`.
  *Why:* one file write per session instead of one per click.

- **Pages are a linked list.** [`SkinViewController`](Assets/Scripts/Components/SkinViewController.cs) builds one page per collection and remembers which skins on each page are still locked, so "unlock random" only picks from the current page and hides itself when that page has nothing left. [`CatalogController`](Assets/Scripts/Components/CatalogController.cs) keeps the pages in a `LinkedList<RectTransform>`, moves with `Next` and `Previous`, and swaps the `ScrollRect` content.
  *Why:* next and previous are the only moves the catalog needs, and the ends of the list are just `null` nodes.

## How it was made

Written by hand, without AI, in May 2023. The 2025 commits only upgrade the project to Unity 6 and update this README; the game code is unchanged since 2023.

## Getting started

1. Open the project in Unity 6000.2.6f2.
2. Open `Assets/Scenes/Main.unity` and press Play.

The save file is `SkinData.json` in `Application.persistentDataPath`. Delete it to start over, and also after changing a collection, because saved skins are matched to assets by position.

### Adding skins

1. Create a skin with **Create > Data > SkinData**, then set its sprite and whether it starts unlocked.
2. Create a collection with **Create > Data > SkinDataCollection**, add skins to it and save it in `Assets/Resources/SkinData/Collections/`. Each collection becomes one page.

Built with uGUI, TextMeshPro and Newtonsoft Json.
