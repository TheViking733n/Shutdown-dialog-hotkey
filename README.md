# Repurposing the Mail Key to Show Windows Shutdown Dialog

## 📖 Introduction
Most modern keyboards (including Keychron models) have a **Mail key** (envelope icon).  
By default, pressing it opens the system’s default mail client.  
In this guide, we’ll **remap the Mail key** so that instead of launching email, it runs a **PowerShell script** that brings up the Windows **Shutdown dialog**.

We’ll use:
- A PowerShell script (`Show-ShutdownDialog.ps1`)
- A small VBScript wrapper (`Run-ShowShutdownDialog.vbs`) to start PowerShell minimized
- A registry update (`Remap-MailKey.reg`) that binds the Mail key to our script

This way, pressing the Mail key will **open the Windows shutdown dialog** directly, with no extra keystrokes required.

---

## 📂 Folder & File Structure
Create a folder on your D: drive:

```

D:\Cmd scripts
│
├─ Show-ShutdownDialog.ps1
├─ Run-ShowShutdownDialog.vbs
└─ Remap-MailKey.reg

````

---

## 📝 Step 1 — Create the PowerShell script
Save the following as:

**`D:\Cmd scripts\Show-ShutdownDialog.ps1`**

```powershell
Add-Type @"
using System;
using System.Runtime.InteropServices;

public class NativeMethods {
    [DllImport("user32.dll")]
    public static extern IntPtr GetShellWindow();

    [DllImport("user32.dll")]
    public static extern bool SetForegroundWindow(IntPtr hWnd);

    [DllImport("user32.dll")]
    public static extern void keybd_event(byte bVk, byte bScan, uint dwFlags, UIntPtr dwExtraInfo);

    public const int KEYEVENTF_KEYUP = 0x0002;
    public const byte VK_MENU = 0x12; // Alt
    public const byte VK_F4 = 0x73;   // F4
    public const byte VK_UP = 0x26;   // Up Arrow
}
"@

# Get handle to the desktop shell window
$desktopHandle = [NativeMethods]::GetShellWindow()

if ($desktopHandle -eq [IntPtr]::Zero) {
    Write-Error "Could not get handle to shell (desktop) window."
    exit
}

# Bring the desktop to the foreground
[NativeMethods]::SetForegroundWindow($desktopHandle)

# Simulate Alt+F4 (opens shutdown dialog)
Start-Sleep -Milliseconds 100
[NativeMethods]::keybd_event([NativeMethods]::VK_MENU, 0, 0, [UIntPtr]::Zero)
[NativeMethods]::keybd_event([NativeMethods]::VK_F4, 0, 0, [UIntPtr]::Zero)
[NativeMethods]::keybd_event([NativeMethods]::VK_F4, 0, [NativeMethods]::KEYEVENTF_KEYUP, [UIntPtr]::Zero)
[NativeMethods]::keybd_event([NativeMethods]::VK_MENU, 0, [NativeMethods]::KEYEVENTF_KEYUP, [UIntPtr]::Zero)

# Press Up Arrow to highlight first option
Start-Sleep -Milliseconds 300
[NativeMethods]::keybd_event([NativeMethods]::VK_UP, 0, 0, [UIntPtr]::Zero)
[NativeMethods]::keybd_event([NativeMethods]::VK_UP, 0, [NativeMethods]::KEYEVENTF_KEYUP, [UIntPtr]::Zero)
````

---

## 📝 Step 2 — Create the VBScript wrapper

This ensures the PowerShell script launches **minimized** (no console window in your face).

Save the following as:

**`D:\Cmd scripts\Run-ShowShutdownDialog.vbs`**

```vbscript
Set objShell = CreateObject("Wscript.Shell")
objShell.Run "powershell.exe -ExecutionPolicy Bypass -File ""D:\Cmd scripts\Show-ShutdownDialog.ps1""", 2, False
```

* `2` = start minimized
* `False` = don’t wait for it to finish

---

## 📝 Step 3 — Create the Registry file

This overrides the **Mail key (AppKey 15)** and points it to the `.vbs` launcher.

Save the following as:

**`D:\Cmd scripts\Remap-MailKey.reg`**

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\AppKey\15]
"ShellExecute"="wscript.exe \"D:\\Cmd scripts\\Run-ShowShutdownDialog.vbs\""
```

---

## ⚡ Step 4 — Apply the Registry Update

1. Double-click `Remap-MailKey.reg`.
2. Accept the UAC prompt (admin rights required).
3. Click **Yes** to add it to the registry.
4. Restart Explorer or reboot your PC.

---

## 🎉 Result

* Press the **Mail key** → Windows will launch your PowerShell script (via VBScript).
* The shutdown dialog will appear with the top option preselected.
* No extra keystrokes required!

---

## 🔄 Restore to Default

If you want the Mail key back to normal behavior, simply delete the `ShellExecute` value:

1. Open `regedit`.
2. Navigate to:

   ```
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\AppKey\15
   ```
3. Delete the `ShellExecute` entry.
4. Restart Explorer.

The Mail key will then go back to opening your default email client.

---

