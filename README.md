A gui app that simplifies the Quality Control process for a company I work at while adding more functionality.

## Cores tab (core labels)

Fills the b&g core label csv straight from the order's log sheet, using the `config!D24#` list (order, upc, roll, qty). Excel isn't needed: easyQC reads the log sheet file itself from the OneDrive synced SharePoint folder (using `tar.exe` and MSXML, which come with Windows 10 and 11).

1. Go to the **Cores** tab and press **open**. The file picker starts in `000-Orders`: go into the customer and order folder and pick the order's Log Sheet.
2. Type your initials in **QC By**, uncheck any rolls you don't need, then press **start**.
3. Click the b&g logo to print. About 1.5 seconds after each click easyQC marks that roll as sent and writes the next checked roll, so just keep clicking the logo.

- **print all** prints every checked roll by itself: it clicks the b&g logo for one roll (the mouse moves on its own, so leave it alone), waits for that roll's job to show up in the Windows print queue, marks the roll sent and goes on to the next. If no job shows up it clicks once more, then stops with a message and leaves the roll checked. **stop** (or **Esc**) finishes the roll being printed, then stops. It needs the logo area set (once more if it was set before print all existed) and the Label Preview open and not covered
- **↻** reads the log sheet again (e.g. after it was changed and synced)
- the **all** box checks or unchecks every roll at once (it's gray when only some are checked)
- **double-click** a roll to write only that roll (e.g. to reprint it with your initials)
- **back** writes the previous roll again so the next logo click reprints it
- **pause** ignores logo clicks until you press **resume**
- sent rolls are remembered per order in `config.ini` and start unchecked the next time the order is opened

**First time setup:**
- in SharePoint, use **Add shortcut to OneDrive** on `000-Orders` so it syncs to File Explorer. The file picker starts there by itself (or wherever the last log sheet was opened from)
- press **set logo area** and hold the mouse (don't click) over the top-left corner of the b&g logo, then the bottom-right corner when asked. The status bar says "Logo click seen" for each click on the logo. If the b&g program runs as administrator, Windows hides those clicks from easyQC, so easyQC offers to restart itself as administrator (when setting the logo area and when pressing **start**).

The roll list is what Excel last saved in the log sheet, so save any changes in Excel and let OneDrive sync before opening it. The wait after a logo click can be changed with `delay=` (ms) under `[cores]` in `config.ini`.
