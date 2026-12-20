<p align="right">
  <a href="https://github.com/can-sevinc/horizon"><picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/brand/attribution/powered-by-horizon-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/brand/attribution/powered-by-horizon-light.svg" alt="Powered by Horizon" width="169" height="34"></picture></a>
</p>

# <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/brand/horizon-mark-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/brand/horizon-mark-light.svg" alt="" width="40" height="40"></picture> Job applications

My job search, tracked with [Horizon](https://github.com/can-sevinc/horizon). Each application is an issue and a card on the [project board](https://github.com/yelizsevinc/jobs/projects).

> <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-privacy-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-privacy-light.svg" alt="" width="24" height="24"></picture> Keep this repository private. The issues have your applications, notes, and salaries.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-save-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-save-light.svg" alt="" width="24" height="24"></picture> Add an application

- Click the bookmark on a job post. The form opens with the details filled in.
- On your phone, or for a recruiter message: [new application form](https://github.com/yelizsevinc/jobs/issues/new?template=application.yaml).
- To save a job for later, set **Stage** to **Wishlist**.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-right-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-right-light.svg" alt="" width="640"></picture></p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-commands-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-commands-light.svg" alt="" width="24" height="24"></picture> Update an application

Move the card on the [board](https://github.com/yelizsevinc/jobs/projects), or start a comment with a command:

| Command | What it does |
| --- | --- |
| `/interview` | Interview notes. Adds 1 to **Interviews**. |
| `/next 2026-12-01 call them` | Plans the next step |
| `/applied` | You applied for a wishlist job |
| `/hold` | Puts the application on hold |
| `/offer` | You got an offer |
| `/followedup` | You sent a follow-up |
| `/withdraw` | You stopped the process |
| `/rejected` | They said no. Closing the issue does the same. |

Every new issue gets a comment with the full list. To change the comments that the commands write, edit the files in [`templates/comments`](templates/comments).

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-offset-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-offset-light.svg" alt="" width="640"></picture></p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-board-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-board-light.svg" alt="" width="24" height="24"></picture> What happens by itself

- A reminder comment when an application needs a follow-up
- The `ghosted` label when an application gets no answer
- A [weekly summary](https://github.com/yelizsevinc/jobs/issues?q=label%3Asummary) every Monday
- A daily check of the setup. Problems show up as an issue with the `maintenance` label.
- A pull request when a new version of Horizon is out

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-left-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/brand/dividers/horizon-divider-left-light.svg" alt="" width="640"></picture></p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-settings-dark.svg"><img src="https://can-sevinc.github.io/horizon/assets/v1/icons/icon-settings-light.svg" alt="" width="24" height="24"></picture> Settings and more

Your settings are in [`config.yaml`](config.yaml). `telemetry: false` turns off the anonymous install counter, which only adds 1 once, at setup. After a change, run [Actions > Setup](https://github.com/yelizsevinc/jobs/actions/workflows/setup.yaml).

Export, import, periods, and everything else: https://can-sevinc.github.io/horizon/
