# Mise à jour du jeu 1.6.5f1 (Parks & Adventures) : impact sur EAI

- Avant : 1.6.2f1 (tag `v1.6.2f1` dans `__CS2 Code`, commit `23e58d69`)
- Après : 1.6.5f1 (commit `4db60ec6`)
- Branche EAI : `Game-1.6.5f1` (locale, basée sur `Database-rework` @ `affd2e0`, **ne pas publier**)
- Méthode : `git diff 23e58d69 4db60ec6 -- Decompiled` (~1 000 fichiers, sans les fichiers générés), croisé avec
  tous les types du jeu que le code d'EAI utilise (`MOD/`, `EAI.cs`, sans `MOD/OldImporters/`). Le changelog complet du
  jeu est dans `__CS2 Code/Changelogs/1.6.5f1.md`.

## En bref

**Aucune rupture d'API trouvée.** Aucun type, champ, méthode ou champ lu par réflexion (`PrefabSystem.m_Prefabs`,
`m_PrefabIndices`, `SurfaceAsset.m_Floats/m_Ints/m_Vectors`) utilisé par EAI n'a été supprimé ou renommé. Les seules
suppressions / renommages du jeu sont dans `PDX.SDK` (staging metadata des mods), qu'EAI n'utilise pas.
EAI devrait compiler tel quel contre les nouvelles DLL (à confirmer par un build).

Ce qui change du comportement et peut se voir dans le jeu :

| # | Sujet | Impact sur EAI | Priorité |
|---|---|---|---|
| 1 | Priorité de rendu des surfaces bornée | Valeurs de `_DrawOrder` / `m_RendererPriority` hors de [-199, -1] écrasées | Moyenne |
| 2 | Nouvelle couche de surface (`SurfaceLayerData`) | Les surfaces EAI héritent de la couche Below / Above sans rien faire ; à tester | Moyenne |
| 3 | Decals sur les maillages qui ne les reçoivent pas | Decals qui ne visent que Vehicles / Creatures / Other : file de rendu modifiée | Basse |
| 4 | Fusion de catégories UI (`UIAssetCategoryMerge`) | Une catégorie vanilla utilisée par EAI peut maintenant être fusionnée dans une autre | Basse (à vérifier) |
| 5 | `AreaPrefab.Initialize` remet `AreaGeometryData.m_Type` à `None` | Neutre pour les surfaces (le type est remis par `AreaInitializeSystem`) | Info |
| 6 | Chargement de partie : attente des mods (`WaitForModsLoaded`) | Rien à changer ; peut décaler le timing du late pass | Info |
| 7 | `PublishConfiguration.xml` : `GameVersion` = `1.5.*` | Déjà périmé ; passer à `1.6.*` | À faire |
| 8 | Dépendance ExtraLib | EL doit aussi être compatible 1.6.5f1 | À vérifier |

## Détails

### 1. Priorité de rendu des surfaces (AreaBatchSystem)

`Game.Rendering.AreaBatchSystem` calcule maintenant la priorité ainsi :

```csharp
int num = math.clamp(authoredPriority, -199, -1);
return tier switch { BatchTier.Below => num - 400, BatchTier.Default => num - 200, _ /* Above */ => num };
```

Avant, `RenderedArea.m_RendererPriority` était utilisé tel quel. Toutes les surfaces (vanilla comprises) sont décalées
de la même façon, donc l'ordre relatif est conservé **tant que la valeur est dans [-199, -1]**.

Dans EAI :
- `RenderedArea.GetRendererPriorityByCat` ([RenderedArea.cs:58](MOD/AssetImporter/Components/RenderedArea.cs:58)) donne
  -100 à -95 : OK.
- `SurfacesImporter` ([SurfacesImporter.cs:57](MOD/AssetImporter/Importers/SurfacesImporter.cs:57)) prend `_DrawOrder`
  du `Material.json`. Une valeur `0` ou positive (ex. `decal.json` dans `ExempleJSON` a `_DrawOrder: 0`, mais c'est un
  decal) ou < -199 venant d'un créateur sera ramenée à -1 / -199 : plusieurs surfaces peuvent se retrouver à égalité.
- Fait : EAI borne la valeur à l'import et logue un warning avec le nom de la surface. Reste à le documenter dans le wiki.
- Depuis les couches Below / Above (point 2), `_DrawOrder` ne départage plus que les surfaces d'une même couche.

### 2. Couche de surface Below / Above (`SurfaceLayerData`)

- `SurfacePrefab.GetArchetypeComponents` ajoute `Game.Areas.SurfaceLayerData` (`SurfaceLayer` : `None`, `Below`, `Above`).
- La couche est choisie par l'outil d'aire (nouveau binding `tool.surfaceLayer`, `AreaToolSystem`, `GenerateAreasSystem`)
  et utilisée par `AreaBatchSystem` pour le tier de rendu (voir 1).
- Les surfaces EAI sont des `SurfacePrefab` : elles reçoivent le composant automatiquement. Les anciennes sauvegardes
  sont migrées par `RequiredComponentSystem`. Rien à changer dans le code, mais **à tester en jeu** : placer une
  surface EAI en Below et en Above, et charger une ancienne sauvegarde avec des surfaces EAI.

### 3. Réception des decals (ManagedBatchSystem)

- Nouveau `MaterialKey.receivesDecals` : vrai si `decalLayerMask == -1` ou s'il contient `Terrain | Roads | Buildings`.
- Sinon, `DisableDecalReceptionForUntargetedLayer()` déplace la file de rendu (2225–2450 → 2000+, 2475–2500 → 2450+),
  met `_SupportDecals = 0` et peut remplacer le template par `MaterialLibrary.GetNoDecalMaterial(...)` (nouveau champ
  `MaterialDescription.m_NoDecalMaterial`).
- Pour un decal, `decalLayerMask` = `DecalProperties.m_LayerMask`. EAI le lit de `colossal_DecalLayerMask`
  ([DecalsImporter.cs:45](MOD/AssetImporter/Importers/DecalsImporter.cs:45)). Un decal EAI qui ne vise **que**
  Vehicles / Creatures / Other passe par ce nouveau chemin. Cas rare ; à vérifier si un créateur s'en plaint.
- Nouveau aussi : mélange de surfaces sur les routes (`_SurfaceBlend*`), pas lié à EAI.

### 4. Catégories UI : fusion et groupes additionnels

- `UIAssetCategoryMerge` (nouveau composant sur une `UIAssetCategoryPrefab`) : la catégorie n'est plus ajoutée au menu,
  ses objets vont dans `m_MergeInto`. `UIObject.LateInitialize` passe par `UIAssetCategoryMerge.Resolve(m_Group)`.
- Pour EAI : les catégories créées par EAI ne sont pas concernées. Si une catégorie **vanilla** dans laquelle EAI range
  ses assets a été fusionnée (données des prefabs, invisible dans le code), les assets EAI apparaîtront dans la
  catégorie cible. À vérifier en jeu dans la barre d'outils (Decals, Surfaces, NetLanes).
- `UIAdditionalGroups` (nouveau) : un même objet peut apparaître dans plusieurs catégories. Voir « Améliorations ».

### 5. `AreaPrefab.Initialize`

Nouvelle surcharge qui met `AreaGeometryData.m_Type = AreaType.None` ; `AreaInitializeSystem` ne met le type de l'aire
que s'il vaut `None` (permet à un prefab de forcer son type). `AreaType` gagne `OverlayDistrict` (avant `Count`).
EAI ne touche pas `AreaGeometryData` : neutre. Le commentaire sur le crash dans `AreaInitializeSystem`
([ImportersUtils.cs:196](MOD/AssetImporter/ImportersUtils.cs:196)) reste valable (le code concerné n'a pas changé de
forme).

### 6. GameManager

- Avant de charger une partie ou l'éditeur, le jeu attend la fin du chargement des mods PDX (`WaitForModsLoaded`,
  timeout 60 s si l'enregistrement n'a pas démarré). Le cycle `IMod.OnLoad` / `ModManager` n'a pas changé
  (`Game.Modding` intact).
- EAI lance son late pass par coroutine ([AssetsImporterManager.cs:126](MOD/AssetImporter/AssetsImporterManager.cs:126)) :
  rien à changer, mais à surveiller si le timing du import change (ex. partie chargée avant la fin de l'import).
- Steam Cloud n'est plus enregistré comme base d'assets si le cloud n'est pas supporté : sans effet sur
  `EAIAssetDatabase`.

### 7. Autres changements dans des types utilisés par EAI (sans impact)

| Type | Changement | Effet |
|---|---|---|
| `RenderPrefab` | `m_IndexCountLODOverride`, `GetIndexCountForLOD()`, `GetSurfaceAssetGuid(int)` | EAI met `indexCount = 1` sur les decals ; l'override vaut 0 → comportement identique |
| `ObjectMeshInfo` | `bool m_IsPlaceholder` | `AddObjectMeshInfo` ([ObjectGeometryPrefab.cs](MOD/ClassExtension/ObjectGeometryPrefab.cs)) laisse `false` : OK |
| `ObjectGeometryPrefab` | nouveau `BoneType.LengthwiseWorkingRotation` | aucun |
| `SpawnableObject` | `SpawnableCategories m_Categories` | non utilisé par les importeurs actuels |
| `InfoviewPrefab` | `m_SkipMissingDependencies` | `sys.cs` lit seulement l'infoview `None` |
| `PrefabSystem` | log verbose des dépendances d'infoview, `SignatureBuilding.UpgradeLegacyPrefab` | champs lus par réflexion inchangés |
| `PrefabAsset` | `static Action<PrefabAsset,string,string> onMissingReference` | voir « Améliorations » |
| `TextureAsset` | `ReleaseData()` ; `VTSurfaceDataHandler` libère maintenant les textures qu'il charge | EAI ne fait pas de VT lui-même |
| `MaterialLibrary` | `m_NoDecalMaterial`, `GetNoDecalMaterial` | le dump debug des matériaux ([AssetsImporterManager.cs:484](MOD/AssetImporter/AssetsImporterManager.cs:484)) marche toujours |
| `ImportMode` | `LOD0/1/2`, `AllLODs` ; `All` inclut les LOD | non utilisé par EAI |
| `UIAssetCategoryPrefab` | ajout au menu seulement si non fusionnée | voir 4 |
| `MeshSystem` | refactor du retrait des groupes fusionnés | aucun ; `CurveProperties` toujours lu de la même façon |

Inchangés (vérifié) : `SurfaceAsset`, `DecalProperties`, `CurveProperties`, `NetLanePrefab`, `NetLaneGeometryPrefab`,
`UtilityLane`, `RenderedArea`, `EnclosedArea`, `AssetPackPrefab`, `AssetPackItem`, `EditorAssetCategoryOverride`,
`ObsoleteIdentifiers`, `PrefabBase`, `ComponentBase`, `PrefabID`, `AreaGeometryData`, `StaticObjectPrefab`,
`AssetDatabase`, `LocalizationManager`, tout `Game.Modding`, `Colossal.Json`, `Colossal.Core`.

Les templates JSON des composants (migrateur) ne sont donc pas à régénérer : aucun champ sérialisé des composants
gérés par EAI n'a changé.

## Améliorations possibles grâce à la mise à jour

1. **Surfaces de routes / chemins de parc** : `NetSurfacePrefab` (+ `NetSurfaceBlendPrefab`, `NetSurfaceConnectionPrefab`,
   `NetSurfaceCrossPrefab`) permet des surfaces sélectionnables sur les chemins. Un nouvel importeur « NetSurfaces »
   serait le prolongement naturel des importeurs Surfaces / NetLanes. Le mélange (`_SurfaceBlend*`) attend des textures
   `_WorldspaceAlbedo/NormalMap/MaskMap`, que les surfaces EAI ont déjà.
2. **`UIAdditionalGroups`** : ranger un asset EAI à la fois dans sa catégorie EAI et dans une catégorie vanilla.
3. **`UIAssetCategoryMerge`** : option pour fusionner les catégories EAI d'un pack dans une catégorie existante au lieu
   de multiplier les onglets.
4. **`PrefabAsset.onMissingReference`** : signaler dans le log EAI (ou invalider l'entrée de la base) quand un prefab en
   cache référence un asset disparu, utile pour `Database-rework`.
5. **Variations de couleur** (`MeshColorVariation`, `ColorVariation*`, palettes de placement) : à étudier pour les
   decals si elles s'appliquent aux objets à `DecalProperties`.
Pas possible : fixer une couche de surface (Below / Above) par prefab. `SurfaceLayerData` est un composant d'instance,
choisi par le joueur dans l'outil d'aire au placement (défaut Below) ; le prefab n'a rien qui le règle.

## À faire / à vérifier

- [x] Build d'EAI contre les DLL 1.6.5f1 (Release : 0 erreur, 4 warnings CS0649 déjà présents avant).
- [ ] ExtraLib compatible 1.6.5f1 (dépendance directe, hors de ce repo).
- [x] `Properties/PublishConfiguration.xml` : `GameVersion` `1.5.*` → `1.6.*`.
- [ ] En jeu : import complet (Decals, Surfaces, NetLanes, AssetPacks), puis import depuis le cache de la base.
- [ ] En jeu : surfaces EAI en Below / Above, ordre de rendu entre surfaces EAI et vanilla.
- [ ] En jeu : catégories de la barre d'outils (fusion éventuelle de catégories vanilla).
- [ ] Charger une sauvegarde 1.6.2 contenant des surfaces / decals EAI.
- [x] Borner `_DrawOrder` des surfaces à [-199, -1] à l'import, avec un warning (point 1) :
  `SurfacesImporterNew.ClampRendererPriority`, appelé à la fin de `ProcessMaterialJSON`.
