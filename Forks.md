![custom forks](https://user-images.githubusercontent.com/37757984/82701890-d2a56880-9c25-11ea-8ed8-fc287b7ae883.png)

**Comma does not validate custom forks for safety. Install them at your own risk.**

*Unsafe forks will get you banned from Comma servers and their associated services.*

[◄ Home](https://github.com/commaai/openpilot/wiki)

openpilot [forks](https://en.wikipedia.org/wiki/Fork_(software_development)) are used for various purposes, often for use on a certain vehicle or for the development and testing of new features.

Fork installation options from a subjective easiest to harder:

### Shane's Fork Installer at https://smiskol.com/fork/
  * Quick Usage: "Uninstall openpilot" in ⚙️ Settings and enter a custom URL of Shane's Fork Installer to install.
    * Example
      * Target Repository: https://github.com/some_fork_maintainer_username/openpilot / Target Branch: some_git_branch_name
      * At installation where you choose "Custom Software (Advanced)", instead of `https://openpilot.comma.ai` enter `https://smiskol.com/fork/some_fork_maintainer_username/some_git_branch_name` for the installer link. Do you see where `some_fork_maintainer_username` and `some_git_branch_name` come from in making that installer link?
  * Assumes the repository name is `openpilot` on GitHub but some forks such as Dragonpilot have setup redirects to work around this hardcode. 
  * No SSH, no terminal, no software, and no computer is needed.
  * Takes a long time to recompile non-precompiled forks or branches when switching.
  * Uninstalling as part of the installation wipes settings and data. The upside is you can look at this as always starting with a clean slate with this method.
  * Black screen or unbootable fork? See https://youtu.be/0MPv_hSH3hk?t=218 and do a factory reset from recovery for C2 and https://www.youtube.com/watch?v=gNnRmEyVSVQ 's 1st part for C3's factory reset.
  * If you're a developer, you should look at the other options below.
### Fork manager at [emu-sh/.oh-my-comma](https://github.com/emu-sh/.oh-my-comma) see: [demo](https://emu.sh/demo.gif)
  * Requires [SSH-ing][ssh] and setup.
  * Requires some knowledge of Linux shell behavior.
  * Maintained
### [JFrux's guide for installing forks](https://medium.com/@jfrux/comma-eon-installing-a-fork-of-openpilot-5c2b5c134b4b).
  * Kind of old and neglected. JFrux has been MIA from the comma.ai and openpilot communities for a long time.
  * Stuff is broken like SSH now requiring GitHub accounts and keys and Workbench being broken.
  * Currently broken but still ranks really highly on search engines beating this page down. That's not a good thing. But you're here. That's good.
  * Still a reference for those wishing to run bare Git commands.

If you just want something to help you SSH into your device, check out [Utilities for Developers](https://github.com/commaai/openpilot/wiki/Utilities-for-developers)


Owner(s)       | Link                                                                | Description
------------- | ------------------------------------------------------------------- | -----------------------
@spektor56        | [spektor56](https://github.com/spektor56/openpilot)                 | For Honda/Toyota and a small subset of Hyundai vehicles only.  Replicates the behaviour of Honda Safety Sense.  Supports Bosch, Nidec, and pedal.
@sunnyhaibin       | [sunnyhaibin](https://github.com/sunnyhaibin/openpilot)                       | Hyunida/Kia/Genesis (HKG), Honda, Subaru, Toyota cars. Equipped with community-loved Modified Assistive Driving Safety (MADS) Mode for supported cars. Optimized and enhanced openpilot driving experience with rich features.
@kegman       | [kegman](https://github.com/kegman/openpilot)                       | Largely supports Honda. Has many various customization options.
@zorrobyte        | [zorrobyte](https://github.com/zorrobyte/openpilot)                 | Close to stock, automatically learns your curvature factor for better curve handling. Also supports the highly-accurate Zorro Steering Sensor (ZSS).
@ErichMoraga      | [ErichMoraga](https://github.com/ErichMoraga/openpilot)             | Toyota / ZSS
@xx979xx          | [xx979xx](https://github.com/xx979xx/openpilot/tree/HKG_community)  | Hyundai / Kia / Genesis
@eFini            | [dragonpilot](https://github.com/dragonpilot-community/dragonpilot) | Heavily modified fork of openpilot with many different customizations accessible via UI.
@jyoung8607       | [jyoung8607](https://github.com/jyoung8607/openpilot)               | Volkswagen
@ShaneSmiskol     | [Stock Additions](https://github.com/ShaneSmiskol/openpilot)        | Close to stock, has an implementation of following distance profiles similar to the stock Toyota cruise control system. Supports Prius w/ ZSS
@bugsy924         | [bugsy924](https://github.com/bugsy924/openpilot)                   | Subaru (Recommended to use use mlp's fork which contains Bugsy's work).
@mlp              | [martinl](https://github.com/martinl/openpilot)                     | Subaru (In progress PR supporting both Global and Pre-Global models).
@afa              | [Afa](https://github.com/Rming/openpilot)                          | Honda fork for Chinese users who like customization
@Ponzu       | [Ponzu07](https://github.com/ponzu07/openpilot)                       | Japanese?
@PaulLee       | [cebu13](https://github.com/cebu13/openpilot)                       | Korean version
@LexusRXopenpilotUG (org) <br/> -> @nelsonchen  <br> -> @sumedhekaru | [LexusRXopenpilotUG](https://github.com/LexusRXopenpilotUG/openpilot)     | Un-upstreamable daily auto-generated patch of comma branches and some community forks for Lexus RX longitudinal users to allow lower highway RPMs, quieter rides, and higher mileage.

# Development

Helpful tips for creating and maintaining a successful openpilot fork.

- comma.ai suggests familiarizing yourself with [functional safety](https://en.wikipedia.org/wiki/ISO_26262) before starting development on a custom fork.

- Here's where some of the commonly modified openpilot files are:
  - [longcontrol.py](https://github.com/commaai/openpilot/blob/master/selfdrive/controls/lib/longcontrol.py): Controls gas and brakes from an input desired speed, using a PI controller

  - [lane_planner.py](https://github.com/commaai/openpilot/blob/master/selfdrive/controls/lib/lane_planner.py): Calculates `dPoly` (the path openpilot tries to drive) from input lane line and path polys from the model

  - [planner.py](https://github.com/commaai/openpilot/blob/master/selfdrive/controls/lib/planner.py): Has longitudinal acceleration limits. Picks the slowest longitudinal solution to use for cruise control (between set speed and the two longitudinal MPCs)

  - interface.py (path: selfdrive/car/YOUR MAKE/interface.py): Houses the tuning values for each car. Specifies custom alerts/events for that make. Inherits from [interfaces.py](https://github.com/commaai/openpilot/blob/master/selfdrive/car/interfaces.py)

- [From @Torq_boi](https://discordapp.com/channels/469524606043160576/538741329799413760/695014354428362868): `A lot of people seem to be changing the CAMERA_OFFSET parameter. So I just want to make clear that that just modifies the laneline positions, not the predicted path. If you want the car to consistently drive more left or right you should change the path too. Since OP sometimes relies on lanelines sometimes on path, having them mismatched can cause weirdness.`

# Custom Fork Do's and Don'ts

Forks can change many of the fundamental pieces of openpilot software. Because of this, custom forks are expected to maintain certain safety procedures in order to access comma.ai's server infrastructure.

## Do's

- Mess with the UI, there's tons of information in openpilot begging to be displayed. We have so much data that isn't shown.

- Change the tuning of your car to be good. Most of the stock tunings are actually quite bad.

- Experiment with new control algorithms. Right now it's using simple algorithms that don't accurately model the actuators on the car.

- Add advanced features like traffic lights and navigation!

- [Overview of the safety of openpilot (SAFETY.MD)](https://github.com/commaai/openpilot/blob/master/SAFETY.md)

## Don'ts

- By and large, comma.ai recommends developers to not touch any of the [panda safety code](https://github.com/commaai/panda) to add new features or modify existing behavior. One exception is `unsafe_mode` defined in [`safety_declarations.h`](https://github.com/commaai/panda/blob/master/board/safety_declarations.h), near the bottom. Some definitions of what each mode does can also be found in that file.

  - If you would like to propose a change in panda safety, consider opening a pull request.

- The integrity of the time variables in the [driver_monitor.py](https://github.com/commaai/openpilot/blob/master/selfdrive/monitoring/driver_monitor.py) file must remain consistent with what's been predefined by comma.

- Don't use the car's Parking Assist parameters to drive at highway speed. Don't promote to other users. See medium article for more details: https://medium.com/@comma_ai/safer-control-of-steering-362f3526c9ab

*NOTE: To fork maintainers. Disabling or nerfing safety features may get you and your users banned from our servers. comma.ai strongly discourages the use of openpilot forks with safety code either missing or not fully meeting the requirements defined in [SAFETY.md](https://github.com/commaai/openpilot/blob/master/SAFETY.md).*


# Fork Management
## How do I pull branches from multiple forks since GitHub only allows one fork per origin repo?
Instead of forking multiple fork repositories based on [commaai/openpilot](/commaai/openpilot), you can choose specific branches you want to bring over to your own repository from other fork maintainers.

There's an easy way to do this which only involves using the GitHub website, and a more involved way which requires a local clone of your own fork as well as executing a few Git commands.

- The Easy Way

  This way takes advantage of GitHub's edit & PR (pull request) functionality. 
  - Find the branch you want to bring to your own fork from another user.
  - Click on a file that isn't important to openpilot, such as the [README.md file](https://github.com/commaai/openpilot/blob/master/README.md) (click to use as an 
example). Or you can edit a file you want to change in the first place.
  - Then find the edit button above the file and click it. Make a small change and click the green "Propose changes" button.
  - The name outlined in red is the new name of the branch on your repo you copied over:

  ![](https://i.imgur.com/EJVURTk.png)
  - Exit the pull request page and you can now go into your branches to rename it.

- The Git Way

  Use this method if you know a bit of Git already and would like more control over pulling branches from other users. Prerequisites: You've cloned your fork locally and have Git set up to push and pull from your fork.

  Variables defined:
  - `USERNAME`: The GitHub username of the fork maintainer you would like to copy a branch from.
  - `THEIR_BRANCH`: The branch on `USERNAME`'s fork you want to copy over to yours.
  - `ANY_NAME_FOR_BRANCH`: Can be identical to `THEIR_BRANCH` (as long as it doesn't already exist on your fork!), or a new name you want their branch to be called once uploaded (pushed) to your fork on GitHub.

  Now let's get started:
  - `git remote add USERNAME https://github.com/USERNAME/openpilot` - This adds a Git remote pointing to `USERNAME`'s repository on GitHub to your local repository so you can pull from it.
  - `git fetch USERNAME` - This fetches all of the fork maintainer's branches and tags. Re-run this every time you want to pull a new branch from this fork.
  - `git checkout -b ANY_NAME_FOR_BRANCH USERNAME/THEIR_BRANCH` - Checks out a local branch called `ANY_NAME_FOR_BRANCH` that tracks branch `THEIR_BRANCH` from `USERNAME`.

  To push to your fork:
  - `git push -u origin` - This will push the fork's branch you just pulled and checked out to your own fork with the name `ANY_NAME_FOR_BRANCH` by default.

[ssh]: https://github.com/commaai/openpilot/wiki/SSH