# V1.0 Modpack

Minecraft **1.21.1** · NeoForge **21.1.268** · 166 mods

The pack updates itself: every time you press Launch, it checks this repo and downloads any changes before the game starts. You only set it up once.

You need [Prism Launcher](https://prismlauncher.org/download/) and a Minecraft Java account.

---

## Option 1: Import the ready-made instance (easiest)

1. Get the instance `.zip` file from the server owner.
2. In Prism Launcher, click **Add Instance → Import**, pick the `.zip`, and click **OK**.
3. Select the new instance and click **Launch**. The first launch downloads every mod, which takes a few minutes.

That's it. Skip to [First launch](#first-launch).

---

## Option 2: Set it up yourself

### 1. Install Prism and sign in

1. Download and install [Prism Launcher](https://prismlauncher.org/download/).
2. Open it and sign in with your Microsoft account (click **Accounts** in the top-right → **Manage Accounts** → **Add Microsoft**).

### 2. Create the instance

1. Click **Add Instance**.
2. On the **Custom** page:
   - **Name:** `V1.0` (or anything you like)
   - **Version:** `1.21.1`
   - **Mod loader** (bottom of the window): pick **NeoForge**, then version **21.1.268**
3. Click **OK**.

### 3. Add the installer

1. Download **`packwiz-installer-bootstrap.jar`** from the [packwiz-installer-bootstrap releases page](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest).
2. In Prism, right-click the instance → **Folder**.
3. Open the **`minecraft`** folder inside it (it may be called **`.minecraft`**). If neither exists, create a folder named `minecraft`.
4. Put `packwiz-installer-bootstrap.jar` in that folder.

### 4. Add the pre-launch command

1. Right-click the instance → **Edit** → **Settings** → **Custom commands** tab.
2. Tick the **Custom commands** box.
3. Paste this into **Pre-launch command**:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/GoldenGandalf/Minecraft-Server-Pack/main/pack.toml
   ```

### 5. Give it enough memory

Still in **Settings**, open the **Java** tab, tick **Memory**, and set **Maximum memory allocation** to at least **6144 MiB** (8192 if you have 16 GB of RAM or more). Close the window.

---

## First launch

Click **Launch**. A small installer window appears and downloads the mods, then Minecraft starts.

Some mod authors don't allow automatic downloads. If the installer lists files you need to download by hand, follow the instructions in that window. You only have to do this once per mod.

After that, you don't need to do anything: updates download automatically each time you launch.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Pre-launch command failed" | Check that `packwiz-installer-bootstrap.jar` is in the instance's `minecraft` (or `.minecraft`) folder and that you're online. |
| Java errors / Java not found | Edit the instance → **Settings → Java** → **Auto-detect** or **Download Java**. This pack needs **Java 21**. |
| Game crashes or freezes while loading | Give it more memory (step 5). |
| Mods seem out of date | Close the game and launch again. The pack updates at launch. |

---

## For the pack maintainer

Pack files are managed with [packwiz](https://packwiz.infra.link/). After changing mods or configs:

```
packwiz refresh
git add -A
git commit -m "Describe the change"
git push
```

Players get the update the next time they launch.
