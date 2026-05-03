# LAB 13 — The Blind Spot: Bypassing Android Root Detection with Objection

> "Hook it before it sees you."


---

## The Mission

Where the previous lab used raw Frida scripts to defeat root detection, this lab introduces Objection — a higher-level instrumentation framework built on top of Frida. The goal is the same: make UnCrackable1 believe it is running on a clean, unrooted device. The approach is more structured, and the commands are fewer.

---

## Environment

| Component | Details |
|-----------|---------|
| Host OS | Windows 11 |
| Emulator | Pixel 4a — Android 11 — API 30 |
| CPU Architecture | x86 |
| Frida Version | 17.9.1 |
| Objection Version | 1.12.4 |
| Python | 3.14 |
| frida-server | Already deployed from previous lab |

---

## Prerequisites — Quick Verification

```powershell
python --version
# Python 3.14

pip --version
# pip 26.1

adb devices
# emulator-5554   device

frida --version
# 17.9.1
```

**Screenshot 1 — Prerequisites verification output**
<img width="1159" height="303" alt="image" src="https://github.com/user-attachments/assets/e7332b75-8998-4505-b874-ccb33d144c01" />


---

## Step 1 — Installing Objection

Objection is a Python CLI built on top of Frida that provides ready-made commands for common dynamic analysis tasks — root bypass, SSL pinning bypass, class enumeration, method hooking — without writing a single line of JavaScript.

```powershell
pip install --upgrade objection
```

Installation output confirmed:
- `objection-1.12.4` installed
- All dependencies resolved including `frida>=16.0.0` (already present at 17.9.1)
- `flask`, `litecli`, `delegator-py`, `click` all pulled in

Verification:
```powershell
objection --help
# Usage: objection [OPTIONS] COMMAND [ARGS]...
```

Note: `objection --version` is not a valid flag in v1.12.4 — version is visible in the banner at startup.

**Screenshot 2 — Objection installation complete**

<img width="1261" height="716" alt="image" src="https://github.com/user-attachments/assets/239ffc35-b632-43ab-af60-78a034aba1e2" />


---

## Step 2 — frida-server on the Emulator

frida-server was already deployed and running from the previous lab session. For reference, the setup was:

```powershell
# Verify architecture
adb shell getprop ro.product.cpu.abi
# x86

# frida-server already pushed and running in dedicated terminal
adb shell /data/local/tmp/frida-server

# Verify connectivity
frida-ps -Uai
# 4806  Uncrackable1  owasp.mstg.uncrackable1
```

**Screenshot 3 — frida-ps -Uai confirming device visibility**

<img width="872" height="556" alt="image" src="https://github.com/user-attachments/assets/81c0406c-bc13-4f37-8aef-9e3bd83fe88f" />

---

## Step 3 — Launching Objection on the Target

Objection offers two attachment strategies. For UnCrackable1, which performs root checks immediately on startup, the standard `explore` command was used — Objection spawns the process and attaches before the main thread executes.

```powershell
objection -g owasp.mstg.uncrackable1 explore
```

Note: `-g` is the legacy flag for `--gadget`. Objection 1.12.4 shows a deprecation warning suggesting `-n` or `--name` instead — both work identically.

Objection banner confirms:
```
(object)inject(ion) v1.12.4
Runtime Mobile Exploration
by: @leonjza from @sensepost

owasp.mstg.uncrackable1 (run) on (Android: 11) [usb] #
```

The prompt `owasp.mstg.uncrackable1 (run) on (Android: 11) [usb] #` confirms a live session attached to the target process.

**Screenshot 4 — Objection console connected to target**

<img width="1063" height="348" alt="Screenshot 2026-05-03 120030" src="https://github.com/user-attachments/assets/6413c517-cd37-4fdf-b719-580838e9b400" />


---

## Step 4 — Disabling Root Detection

With the session live, a single command installs all root detection bypass hooks:

```
android root disable
```

Objection response:
```
(agent) Registering job 975458. Name: root-detection-disable
```

Verifying the active job:
```
jobs list
```

Output:
```
Job ID   Type   Name
------   ----   --------------------
975458   hook   root-detection-disable
```

**Screenshot 5 — Objection jobs list showing root-detection-disable hook**
<img width="966" height="457" alt="Screenshot 2026-05-03 120117" src="https://github.com/user-attachments/assets/b6c6e1f8-9fe2-4d51-9a1a-66c8cf1b38bb" />

---

## Step 5 — What android root disable Actually Does

Behind the command, Objection injects a Frida script that hooks the following Java-side checks:

| Hook Target | Action |
|-------------|--------|
| `android.os.Build.TAGS` | Forces return value to `release-keys` |
| `java.io.File.exists()` | Returns `false` for paths like `/system/xbin/su`, `/system/bin/su`, `busybox` |
| `Runtime.getRuntime().exec()` | Blocks execution of `su` and `which su` |
| Root management package checks | Returns empty or negative results |

These hooks cover the majority of Java-side root detection patterns used by apps in the wild.

---

## Step 6 — Validation

### Before Objection

The app launched and immediately displayed a blocking dialog:

```
Root detected!
This is unacceptable. The app is now going to exit.
[ OK ]
```

Pressing OK terminated the process. The app was completely unusable.

**Screenshot 6 — Root detected dialog before bypass**

<img width="299" height="683" alt="Screenshot 2026-05-03 103727" src="https://github.com/user-attachments/assets/2161024e-ac15-480a-ac72-0358c16bee4a" />


### After android root disable

With job `975458` active, the app rendered its main interface without any detection dialog. The "Enter the Secret String" input field was accessible and the VERIFY button responsive.

**Screenshot 7 — App running cleanly after bypass**

<img width="385" height="420" alt="Screenshot 2026-05-03 110049" src="https://github.com/user-attachments/assets/6dcc0fc9-a586-47f3-99d7-7ba56c04eb76" />


---

## Step 7 — Native Layer Observation (Bonus)

To observe root checks at the native C level, `frida-trace` was used to monitor calls to `open`, `access`, and `stat` from `libc.so`:

```powershell
frida-trace -U -p 5946 -i open -i access -i stat
```

Output:
```
Instrumenting...
open:   Auto-generated handler at __handlers__\libc.so\open.js
access: Auto-generated handler at __handlers__\libc.so\access.js
stat:   Auto-generated handler at __handlers__\libc.so\stat.js
Started tracing 3 functions. Web UI available at http://localhost:46682/

108086 ms  open()
108087 ms  stat()
```

frida-trace confirmed that the app makes native-level file access calls — these are the C-layer root checks probing the filesystem for `su` binaries and suspicious mounts. The web UI at `localhost:46682` provided a visual interface for the traced events with editable handler stubs for `open`, `access`, and `stat`.

**Screenshot 8 — frida-trace output showing native open() and stat() calls**

<img width="929" height="105" alt="Screenshot 2026-05-03 120836" src="https://github.com/user-attachments/assets/0ec8ae0c-7cc1-4c48-a996-43933b7ca2ea" />

**Screenshot 9 — frida-trace Web UI showing instrumented functions**

<img width="1020" height="289" alt="Screenshot 2026-05-03 120850" src="https://github.com/user-attachments/assets/7f3fe060-a3c6-422d-b5eb-9a7169cfb8e6" />

---

## Comparison: Objection vs Raw Frida

| Aspect | Raw Frida (Lab 12) | Objection (Lab 13) |
|--------|-------------------|-------------------|
| Root bypass command | Custom JS script | `android root disable` |
| Lines of code written | ~20 | 0 |
| Spawn mode | `frida -U -f <pkg> -l script.js` | `objection -g <pkg> explore` |
| Visibility into hooks | Manual console logs | `jobs list` |
| Extensibility | Full JS control | Pre-built modules + JS access |
| Native hooks | Manual `Interceptor.attach` | Requires raw Frida script |

Objection trades flexibility for speed. For standard bypass tasks on known patterns, it wins. For apps with custom native checks, raw Frida remains necessary.

---

