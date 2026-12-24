# Privacy information for the review build
Kekkit Launcher is an independent project. 

The review build uses Microsoft's OAuth sign-in through MSAL, the system account broker, or the user's browser.

The launcher does not ask users to enter their Microsoft password in an application-created form.

Microsoft/Xbox/Minecraft authentication exchanges are made with the relevant official services. 

The Minecraft access token is held in the running application's memory; it is not stored in the project's manifest, settings JSON, or diagnostic log.

Windows' authentication broker may retain its own operating-system-managed account information according to Microsoft's policies.

The review build does not send Minecraft sessions, Discord identities, or account tokens to a Kekkit backend, and does not include the experimental server authorization mod.

Startup can fetch the public signed release.json from GitHub without sending Microsoft account/session data; GitHub may process ordinary network information. 

Installation contacts the authorized game and loader sources and the third-party project download URLs listed in the manifest. Those providers may process network information under their own privacy policies.

Local settings include memory, window size, selected features and installation path. The review instance is separate from the user's standard installation.

This page describes the review build, not a future live server service. Any future account linking or server data processing requires an updated policy before release.

Contact: killers0992@gmail.com
