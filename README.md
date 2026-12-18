# Screenshot Share for Tasker

This Tasker project opens the Android share sheet after every new screenshot.
Pick an app in the sheet. The share sheet is the list of apps that can receive pictures.
Everything runs on the phone. No computer, root, plugin, or internet is needed.

## Files and links

- Import file: [ScreenshotShare.prj.xml](https://raw.githubusercontent.com/michaellearns30-ship-it/screenshot-share-tasker/main/ScreenshotShare.prj.xml)
- Repo page: [screenshot-share-tasker](https://github.com/michaellearns30-ship-it/screenshot-share-tasker)

## What it does

- Watches two folders with two File Modified events:
  - `/storage/emulated/0/Pictures/Screenshots/`
  - `/storage/emulated/0/DCIM/Screenshots/`
- Waits 1 second after the file is closed for writing.
- Uses the file that changed (`%evtprm1`). If Tasker does not give a path, it uses the newest PNG in that folder.
- Stops if the file is not an image or was already shared. The last shared file is kept in `%ShotShareLast`.
- Opens the Android share sheet for `image/*` with the title `Save screenshot to...`.

## Import steps

1. On the phone, open the import file link above in Chrome.
2. Save the file. If Chrome shows the XML as text, tap the three-dot menu and choose **Download**.
   The file should be named `ScreenshotShare.prj.xml` in Downloads. If it is saved as `.txt`, rename it to `ScreenshotShare.prj.xml` in the Files app.
3. Open Tasker.
4. At the bottom, long-press a project tab, then choose **Import**.
   If your Tasker version has no long-press Import, open the three-dot menu and choose **Import** (or **Import Project**).
5. Pick `ScreenshotShare.prj.xml` from Downloads.
6. Open the new **Screenshot Share** project tab. It has two profiles and two tasks:
   - `Screenshot Share - Pictures`
   - `Screenshot Share - DCIM`
7. Leave Tasker enabled. The profiles are already switched on.

## Permissions to allow on the phone

Tasker may ask for these while importing or when a screenshot is first seen. Allow them.

- **File access / All files access:** Tasker must read both screenshot folders. Go to
  Settings > Apps > Special app access > All files access > Tasker > Allow.
  On some OnePlus builds this is under Settings > Apps > Tasker > Permissions > Files and media > Allow management of all files.
  If Tasker asks for **Photos and videos**, allow that too.
- **Notifications:** Allow it. Android 13 and newer asks for this. Tasker needs it to keep running in the background.
- **Appear on top / Display over other apps:** Allow it. This lets the share sheet open over the app in front of Tasker.
  Go to Settings > Apps > Tasker > Appear on top (or Special app access > Display over other apps) > Allow.
- **Battery:** Do not let OnePlus stop Tasker in the background.
  - Settings > Apps > Tasker > Battery > Allow background activity (or Unrestricted).
  - Settings > Battery > More settings (or Optimization) > Tasker > Don't optimize.
  - OnePlus also has Settings > Apps > Auto-launch. Turn Tasker on there if present.
- Do not swipe Tasker away from recent apps. You can lock it in the recent apps screen if OnePlus offers that.

Tasker does not need root, Accessibility, or Usage access for this project.

## Test it on the phone

1. Unlock the phone and open any app.
2. Take a screenshot (Power + Volume Down, or your OnePlus three-finger swipe).
3. Wait about 2 seconds. The share sheet should open with the new screenshot and a list of apps.
4. Pick an app and check that the picture arrives there.
5. Close the sheet without picking an app. Take another screenshot. A fresh sheet should appear for the second file.
6. Wait 10 seconds without taking a screenshot. The old sheet should not open again for the first file.

If no sheet appears:

- Open Tasker > Run Log and take a screenshot again. Look for `Screenshot Share - Pictures` or `Screenshot Share - DCIM`.
- Check that both profiles are switched on and Tasker is enabled.
- Check that screenshots really go to one of the two watched folders. Open the Files app and look in `Pictures/Screenshots` and `DCIM/Screenshots`.
- If the profile does not fire at all, edit each profile, tap the File Modified event, change the filter from `ClosedWrite` to `Modified`, and save.
- If the sheet opens but the app says it cannot read the file, update Tasker from the Play Store. Do not replace the share action with a raw file path.

## How to choose which apps show

Android builds the share sheet. It lists installed apps that say they accept pictures (`image/*`).
Tasker does not add or remove apps from that list.

- To remove an app from the sheet, uninstall or disable that app.
- To add an app, install it. Many chat, mail, cloud storage, notes, and file apps accept pictures.
- The top row is Android's Direct Share suggestions, based on people and apps you use often.
- If only one app on the phone accepts pictures, Android may open that app directly and skip the sheet. Install another share app to get the full chooser.
- This project does not set a default app, so the chooser should keep asking every time.

## Why this uses Tasker's Share File action

The task uses Tasker's built-in **Share File** action instead of a raw **Send Intent**.
It still opens Android's standard share chooser for `image/*`, with the title `Save screenshot to...`.

A raw Send Intent that passes a file path or content URI can fail on modern Android.
The app you pick may get "permission denied" or no file, because the sender must create a temporary `content://` address and grant read access.
Tasker's Share File action creates that address and grant for the chosen app, then opens the chooser. This is the one intentional change from the original request.

The event uses Tasker's File Modified event with the `ClosedWrite` filter, so the file has finished writing before the task runs.
Some Android versions ignore the chooser title and show their own default heading. The sheet still works.

## Checks and limits

- The XML was checked with Python: it is well-formed, and its profiles, project links, task order, action codes, and arguments were checked against real Tasker 6.x exports.
- It has **not** been tested on a real OnePlus 12 or a real Tasker install. The phone test above is still needed.
