# RiryTools VPM Listing

The VRChat Creator Companion (VCC) listing for RiryTools (`com.riry.rirytools`), Riry's Animator Templates (`com.riry.animatortemplates`) and RiryTools FTEmulator (`com.riry.ftemulator`). Add it in the VCC under **Settings > Packages > Add Repository**:

```text
https://rionquosue.github.io/rirytools_vpm/index.json
```

Or open [the listing page](https://rionquosue.github.io/rirytools_vpm/) and press **Add to VCC**.

| Package | Source | Fields file | Tags |
|---|---|---|---|
| `com.riry.rirytools` | [Rionquosue/riryunityworkflow](https://github.com/Rionquosue/riryunityworkflow) | [`package.json`](package.json) | `v<version>` |
| `com.riry.animatortemplates` | [Rionquosue/riryanimatortemplates](https://github.com/Rionquosue/riryanimatortemplates) | [`animatortemplates.package.json`](animatortemplates.package.json) | `animatortemplates-v<version>` |
| `com.riry.ftemulator` | [Rionquosue/riryunityworkflow](https://github.com/Rionquosue/riryunityworkflow) | [`ftemulator.package.json`](ftemulator.package.json) | `ftemulator-v<version>` |

#### Releases on this are automatically built from commits on the main tool repositories.

## Features

Tools are grouped as in the Main Menu (Tools > RiryTools > Main Menu). Full descriptions are in [Tools.md](https://github.com/Rionquosue/riryunityworkflow/blob/beta/docs/About/Tools.md).

- **General Tools**
  - Blendshape Sync
      - Jobs copy a master mesh's blendshape weights to child meshes, by name or manual links, automatically or on demand; saved per scene.
  - Import Presets
      - Allows the user to define every file within a folder with a Unity preset that will be applied automatically on import.
      - Gives the ability to call tools like Better FBX from .blend files.
      - Automatic animation extraction before the humanoid import rig is applied (Extract Animations).
  - Constraint Tools
      - Train: drives a bone chain onto physics chains with VRC Parent Constraints and a Motion Time clip; start position None, All or Per bone.
      - Bezier: rigs a bone chain to a cubic Bezier curve with VRC constraints.
      - Insertable prop: a grabbable prop that slides back into its socket, or drops.
      - Dual and Three axis detectors: contacts that read how far an object moves across a plane.
  - PhysBone and Contact Overview
      - Every PhysBone, PhysBone Collider and Contact on an avatar, with the VRChat SDK's own counts for PC and Quest against their performance ranks.
      - Removes empty and duplicate entries from PhysBones' collider lists.
  - AutoSync
      - Commits and pushes the project with Git on save, rebasing onto new remote commits; Git LFS and large-file handling.
  - PopUp Tools
      - Avatar Migration Assistant
          - Replicates a lot of the behaviour present in Pumkin's avatar copier, but specifically shifts tooling to migrate from an old build to a new build.
          - Fallbacks and repathing failsafes, scale detection, etc implemented to minimize human effort between release revisions.
          - Repairs unpacked prefabs by re-linking source and applying scene overrides where able, preventing exploded mesh due to bone index errors.
          - Retargets the new avatar's animations through the object match.
      - IconCap
          - Gives a repeatable, quick-action icon generator.
          - Mostly useful for beta releases or personal avatars.
          - Jobs can be repeated to re-capture each image and apply the effect stack automatically, moves previous captures to a _OLD<n> folder and links menus/prefabs by re-using the old GUID. Moved captures get a fresh GUID.
          - Calls GestureManager to assemble a demo menu item to show the user how the icon will look applied to a menu.
      - Material Cleaner: removes texture slots, floats and colors a material's shader doesn't have, and clears textures that no longer exist.
      - Prefab Cleaner: removes unused prefab overrides.
      - GUID Regenerator, GUID Repair and the Broken Reference Checker
          - Searches GIT commit history.
          - Caches GUID's for scene/prefab object references.
          - Allows the user to redirect the repair if automatic re-linking fails.
          - Allows the user to change all GUID's in a directory so they can manually repair a scene if required without losing work or overwriting existing work when importing an updated avatar file.
- **Menu Tools**
  - Uses GestureManager to create an interactive menu in edit mode.
  - Right click to move, rename, delete, change the order of, or assign an icon to menu items, or add new menus and controls.
  - Automatically determines if a VRCFury Move or Reorder Menu Item or a hard repath is required; destructive variants edit the source directly.
  - Parameter budget with and without VRCFury's Parameter Compressor.
  - Find Unused Params: Expression Parameters and animator parameters nothing uses, removed in one undo step; type mismatches listed.
- **Animator Tools**
  - Find and Replace: strings in animator state behaviours across an avatar's controllers.
  - Clean Animation Keys
      - Imported animations extracted from a .blend or .fbx file often key every bone.
      - Removes all blank keys within a floating point tolerance of rest position ignoring non-zero or non-rest, adding a whitelist or manual remove function for things that are intended to be there.
  - Controller Cleaner: removes animator controller sub-assets nothing reaches.
  - Extract Animations: pulls clips out of a model.
  - Animation Path Repair: finds animation paths that no longer reach an object on the avatar (descriptor, VRCFury and Modular Avatar controllers, or chosen clips), suggests the closest object and repathes them.
- **Debug Tools**
  - Refresh Scripts, Find Null References, Delete GUID Reference Cache, Stop Auto Game, Script Load Guard and Stop all tool scripts.
  - Pipeline Manager Detach and Re-attach: saves and clears the avatar IDs in the open scenes, then puts back the ones VRChat confirms are yours.
  - Menu mockup tool
      - Uses Flexbox style layout editing to arrange blocks.
      - Allows the user to mock-up a menu quickly.
      - Can be used to provide better direction in a feature request, or provide proper direction to clanker slave on how to lay it out (they suck at UI)
      - It is preferable to include one of the mockup yml files when requesting a feature.
- **Right-click only**
  - Hierarchy: Attach To, Invert Global Position, Find scripts that reference this.
  - Project window: Find Unused Assets (moves or deletes a folder's unreferenced files).
- **FTEmulator** (`com.riry.ftemulator`): a face tracking emulator for Play Mode, driven by VRCFaceTracking's OSC output, recordings or manual values, through Gesture Manager.
- **Riry's Animator Templates** (`com.riry.animatortemplates`): animator templates (YGDR and MACS).

# Disclosure:
Much of the content of these tool repositories is vibe coded. I do review it, but I am not an amazing programmer. Use at your own discretion, I do not claim ownership of any of the machine generated code. You can copy, reuse, retool, or do whatever as you please. I only ask that you properly state that LLM generated code was used in the creation of whatever product you create out of this code.

## My stance:
I do not believe that using a tool that has AI assistance in creating it makes the product as a result AI generated. The idea of this is to assist in artists or HUMANS specifically creating what they want to create with less limitations on repetitive action. To that end I have used my unity knowledge to implement tools that will save time on these repetitive actions that are primarily a limitation of Unity's poor workflow to begin with.

# I BELIEVE HUMANS SHOULD DO THE ARTISTIC PART
### But,
AI isn't going anywhere. It has innovated itself out of relevance at the large scales, you can host at home something that only frontier models could do six months ago on ancient hardware like a V100 and get 90% + the features and result quality. Especially cybersecurity will be affected by this (see GLM Flash models being run on small servers, they can be used for brute force reverse engineering with relative ease in a harness like Hermes) and it will trickle to you. Get educated, speak with knowledge, know the limits, know how to keep it out of your life if you want. The important part is that by educating yourself, you take back control over that choice.

Why did I use Claude for this? I'm lazy, built in harness is good enough. It's cheap right now. I expect it won't be in six months time so I'm burning all the tokens on tooling before I have to maintain this code myself. (I have bought many books and intend to do that long term.)


## Contact

For anything that should reach the maintainer directly rather than through an issue, include the reference `y8wi-1eeu-u9xu`.
