# Corne v4 won't connect in VIA / Vial on Linux

  **Symptoms**
  - **usevia.app**: sees the board (`VID: 0x4653 | PID: 0x0004`) but errors with
    *"Corne v4 does not seem to respond like a VIA-enabled keyboard."*
  - **vial.rocks**: gets past the device picker, then hangs forever at
    *"Connecting to the device..."*

  **Cause**
  On Linux the browser can read the USB descriptors (so the device *shows up*),
  but has no permission to read/write the `/dev/hidraw*` node, so the actual
  protocol handshake never completes. It's a **udev permissions** problem, not a
  firmware problem.

  **Fix (Vial firmware)**
  1. Create the udev rule:
     ```bash
     echo 'KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{serial}=="*vial:f64c2b3c*", MODE="0660", GROUP="users", TAG+="uaccess", TAG+="udev-acl"' | sudo tee /etc/udev/rules.d/59-vial.rules
  2. Reload udev:
  sudo udevadm control --reload-rules && sudo udevadm trigger
  3. Unplug and replug the keyboard, reload vial.rocks, click Start Vial.

  Notes
  - The rule matches the serial string vial:f64c2b3c, which only Vial
  firmware advertises. If it connects → you're on Vial and done. If it still
  hangs → the board isn't running Vial firmware (flash Vial or use the VIA rule).
  - TAG+="uaccess" grants access to your logged-in session, so group membership
  usually doesn't matter. 
  - Same root cause affects usevia.app; VIA has its own udev rule matching by VID.
  - The fix persists across reboots and replugs.

  Ref: https://get.vial.today/manual/linux-udev.html
  ```