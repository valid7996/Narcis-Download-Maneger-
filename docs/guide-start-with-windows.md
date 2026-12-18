# How do I stop Narcic DM from starting with Windows?

[← Back to docs index](README.md)

Open **Options**, and on the **General** page untick **Launch Narcic DM on startup**, then click **OK**. Narcic DM then starts only when you open it, or when the browser hands it a download. Tick it again to have Narcic DM start, hidden in the notification area, each time you sign in.

## Steps

1. Open **Downloads → Options** (or **Options** on the toolbar). The **General** page opens.
2. Untick **Launch Narcic DM on startup** to stop it, or tick it to start Narcic DM with Windows.
3. Click **OK**.

![Options, General, with Launch Narcic DM on startup ringed](images/help/howto-startup.webp)
*Ticked, Narcic DM starts with Windows; unticked, only when you open it.*

## What it does when ticked

Narcic DM starts when you sign in, in the notification area with its window hidden, and its downloads, queues and Scheduler run. Click its icon there, or start Narcic DM again, to show the window.

It is off by default. On Linux and macOS, it starts Narcic DM with your session the same way. In a portable copy, which writes nothing to the registry, the box is greyed.

## Narcic DM still starts by itself

- The browser add-on starts Narcic DM when you click a download link and Narcic DM isn't running. To stop that, see [How do I stop Narcic DM from catching downloads?](guide-stop-catching-downloads.md).
- A queue with a start time can wake the computer, and Narcic DM has to be running for it: see [Queues and the Scheduler](queues-and-scheduler.md#wake-the-computer-to-run-a-queue).

## Next steps

- [Why doesn't Narcic DM close when I click X? →](guide-close-or-keep-running.md)
- [Every General setting →](options.md#general)
- [All how-to guides →](how-to.md)
