<div align="center">
  <table width="100%">
    <tr>
      <td align="center" height="220">
        <table>
          <tr>
            <img width="500" height="500" alt="cool-removebg-preview" src="https://github.com/user-attachments/assets/28e3a60e-264a-4d64-83a3-e8e45bb8ce63" />
            <td width="20"></td>
            <td>
              <h1>Jahaan Dhamecha</h1>
              <p>Computer Science &amp; Engineering · Philomath</p>
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
  <p><a href="https://github.com/losts1ghts">GitHub</a> · <a href="https://www.linkedin.com/in/jahaan-dhamecha/">LinkedIn</a> · <a href="mailto:jahaan.exe@gmail.com">Email</a></p>
</div>

## Portfolio

A minimal, single-page portfolio with a looping train-window video, a soft glass panel, gentle petals, and occasional fireworks. It is plain HTML, CSS, and JavaScript—there is no build step.

### Files

- `index.html` — the full page and animations
- `yuji.mp4` — looping background video
- `background.jpg` — video poster and fallback image
- `orbit.svg` — README mark
- `vercel.json` — static-site project settings

### Run locally

Open `index.html` in a browser. Keep the video and image files beside it so the background can load.

### Publish to GitHub

1. On GitHub, create a **new empty repository** called `jahaan-portfolio`. Leave “Add a README” unchecked.
2. Open PowerShell in this folder (the folder containing `index.html`) and run:

   ```powershell
   git init
   git add .
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/jahaan-portfolio.git
   git push -u origin main
   ```

3. Replace `YOUR-USERNAME` with your GitHub username. The repository page will show this README at the top, with the centered header above.

### Deploy with Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import `jahaan-portfolio` from GitHub.
3. Use the **Other** framework preset. Leave the build command blank; this static site needs no build step. Keep the project root at the repository root, then deploy.
4. After the first deploy, future pushes to the connected GitHub repository trigger new deployments.

If you want the README to appear at the top of your **GitHub profile** too, create a separate public repository whose name exactly matches your GitHub username and put this `README.md` in its root. GitHub's [profile README guide](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) explains the requirement.

Vercel's [static site build guide](https://vercel.com/docs/builds/configure-a-build) and [Git deployment guide](https://vercel.com/docs/git) have the current dashboard details.
