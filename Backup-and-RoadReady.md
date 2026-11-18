## How backup works

While you're signed in, every drive is saved to your account automatically and shared with everyone on that driver. You don't need to do anything.

Roadworthy also works **without a connection**, for example on a country road with no signal. Drives are saved on the phone and back up by themselves once you're online again.

## What the status line means

The line just under the driver's name tells you where things stand:

| It says | What it means |
|---|---|
| Backed up just now (or 5 minutes ago) | All good. Everything is saved to your account. |
| Syncing… | Sending or receiving changes right now. |
| Offline. 2 changes waiting to back up | No connection. Your drives are safe on the phone and will back up later. |
| Can't reach the server | The phone thinks it's online but can't get through, often because of a VPN or weak signal. Tap **Sync now** to try again. |
| **Backup problem** (in red) | Something couldn't be saved. Tap it for details. See [below](#kept-on-this-phone-not-uploaded). |
| Signed out. Drives are not backing up. | Tap **Sign in**. Until you do, new drives stay only on this phone. |

**Sync now** sends and fetches everything straight away.

## Kept on this phone, not uploaded

Now and then the server refuses a change. The most common reason: a drive was logged while the driver's log had already been [finished](Progress-and-driving-log#finishing-a-log) on another phone.

Roadworthy **never throws driving time away**. The drive stays on your phone, marked **Kept on this phone, not uploaded**, and a red **Backup problem** line explains why. Tap it, then **Show drive**, to see which drive it is.

- If the log was finished, ask the owner to **reopen** it, then tap **Sync now**.
- For anything else, tap **Sync now** later. If it keeps happening, ask Dave.

## Bringing in hours from RoadReady

Already logged drives in the RoadReady app? You can bring them into Roadworthy.

### 1. Save the report from RoadReady

1. Open RoadReady and go to the driver's **Driving Log** tab.
2. Tap **Export Driving Report**. The report opens.
3. Tap the **download** button to save it to your phone. Note where it was saved, usually **Downloads**.

### 2. Import it into Roadworthy

1. Open the driver and tap the **Driver** tab.
2. Tap **Import hours from RoadReady**.
3. Tap the report. Look in **Recent** or **Downloads**.
4. Roadworthy shows how many drives and hours it found. Check that they match RoadReady, then tap **Import**.

Imported drives are marked **Imported from RoadReady** in History, and as logged by you.

> **The name must match.** The driver's name in the report has to match the name in Roadworthy (capital letters and extra spaces don't matter). If it doesn't, the import is refused, so drives never land on the wrong driver.

- **Road type comes across.** RoadReady's Environment column (Local, Highway, Urban, Rural, Private, Major Road, Parking Lot, Vehicle Awareness, Other) becomes the same road type in Roadworthy.
- **Weather only comes across from notes.** RoadReady's report doesn't include weather, so Roadworthy looks for words like rain, snow, fog or sleet in each drive's notes. Check the imported drives and add any weather that's missing.
- **Importing twice is safe.** Drives that are already there are skipped (and aren't changed).
- Owners, guardians and supervisors can import. Supervisors can only change the drives they imported themselves.
- Starting fresh with a driver who isn't in Roadworthy yet? Tap the name at the top and choose **Import from a RoadReady PDF**. Roadworthy adds the driver with the name from the report, and you become the owner.

## Backup files

You don't need these: your account already keeps everything. A backup file is an extra copy, for the **owner** to keep.

- **Settings → Export backup** saves a file with the drivers you own and their drives.
- **Settings → Import backup** reads one back. Only what's missing gets added; nothing already in the app is changed. Only drivers you own come in; anything else in the file is left out.

Guardians, supervisors and viewers don't need backup files: everything shared with them is in their account. On a new phone, they sign in and it all comes back.

## Getting deleted things back

Nothing is deleted straight away. Deleted things wait for **30 days**, then they're removed for good.

- **Drives**: open the driver, tap **History**, then **Recently deleted**. Tap **Restore**.
- **Drivers**: **Settings → Recently deleted drivers**. Only the owner can restore a driver.

The owner can also choose **Delete forever** to remove something right away. That can't be undone.

## Archived drivers

If a driver you're a guardian or supervisor for is deleted for good by its owner, or you leave or are removed, your phone keeps a **read-only copy** of their drives. Find it under **Settings → Archived drivers**.

An archived copy is only on that phone. It isn't backed up or shared. You can save its driving log as a PDF, and remove it when you no longer need it.

## New phone, or reinstalling

Put Roadworthy on the phone (see [How to install](Install)) and **sign in** with the same email. Everything comes back from your account.

> ⚠️ Before uninstalling, check the status line says **Backed up**. Anything not yet backed up is lost with the app.
