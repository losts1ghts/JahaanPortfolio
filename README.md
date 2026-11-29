<div align="center">
  <table width="100%">
    <tr>
      <td align="center" valign="middle" width="220" height="230">
        <a href="https://your-project.vercel.app">
          <img src="https://github.com/user-attachments/assets/b86964ea-cfaf-4119-b30e-a41f1d7da96c" width="150" alt="Jahaan's silver star logo">
        </a>
      </td>
      <td align="left" valign="middle">
        <h1><a href="https://your-project.vercel.app">That's me</a></h1>
        <h2>Jahaan Dhamecha</h2>
        <p>Computer Science &amp; Engineering<br>Philomath</p>
        <p>
          <a href="https://github.com/losts1ghts">GitHub</a> ·
          <a href="https://www.linkedin.com/in/jahaan-dhamecha/">LinkedIn</a> ·
          <a href="mailto:jahaan.exe@gmail.com">Email</a> ·
          <a href="https://your-project.vercel.app">Visit my portfolio ↗</a>
        </p>
      </td>
    </tr>
  </table>
</div>

> After deploying, replace `https://your-project.vercel.app` above with your actual Vercel URL.

## Portfolio

A minimal, single-page portfolio with a looping train-window video, a soft glass panel, gentle petals, and occasional fireworks. It is plain HTML, CSS, and JavaScript—there is no build step.

### Files

- `index.html` — the full page and animations
- `yuji.mp4` — looping background video
- `background.jpg` — video poster and fallback image
- `cool-removebg-preview.png` — local copy of the README logo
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

3. Replace `YOUR-USERNAME` with your GitHub username. The repository page will show this README at the top.

### Deploy with Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import `jahaan-portfolio` from GitHub.
3. Use the **Other** framework preset. Leave the build command blank; this static site needs no build step. Keep the project root at the repository root, then deploy.
4. After the first deploy, future pushes to the connected GitHub repository trigger new deployments.

If you want the README to appear at the top of your **GitHub profile** too, create a separate public repository whose name exactly matches your GitHub username and put this `README.md` in its root. GitHub's [profile README guide](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) explains the requirement.

Vercel's [static site build guide](https://vercel.com/docs/builds/configure-a-build) and [Git deployment guide](https://vercel.com/docs/git) have the current dashboard details.
