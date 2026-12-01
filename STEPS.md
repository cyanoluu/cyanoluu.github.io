# Put your research group page online with GitHub Pages

You only need a web browser. No installs.

## 1. Create the repository
1. Go to https://github.com and sign in.
2. Click the **+** in the top right, then **New repository**.
3. In **Repository name**, type exactly `yourusername.github.io` (use your own GitHub username, all lowercase).
4. Choose **Public**.
5. Click **Create repository**.

## 2. Add the page
1. On the new repository page, click **creating a new file** (or **Add file → Create new file**).
2. Name the file `index.html`.
3. Open `index.html` from this folder, copy everything, and paste it into the big text box.
4. Scroll down and click **Commit changes**, then **Commit changes** again in the popup.

## 2b. Upload the logo and team photo
1. Click **Add file → Upload files**.
2. Drag in `logo.png` and `team.jpg` from this folder. Keep those exact names, because the page looks for them.
3. Click **Commit changes**.

## 3. Turn on GitHub Pages (if it is not already on)
1. In the repository, click **Settings**, then **Pages** in the left menu.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes, then open `https://yourusername.github.io`.

## 4. Edit the text
1. Open `index.html` in the repository and click the pencil icon (Edit).
2. Replace everything in [square brackets] with your real text.
3. Click **Commit changes**. The site updates within a minute or two.

## 5. Add photos or a logo (optional)
1. Click **Add file → Upload files** and drag in your images (e.g. `jana.jpg`).
2. In `index.html`, replace `<span class="photo"></span>` with `<img src="jana.jpg" alt="Jana Novak">`.

Tip: every "Commit changes" saves a version. Click **History** on a file to see or undo old versions.
