# RIBA' Awareness Website

A responsive React + Vite website based on the supplied website design PDF and Usul Fiqh research DOCX.

## Run locally
1. Install Node.js (LTS).
2. Extract this folder.
3. Open a terminal in the project folder and run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL printed by Vite.

## Publish on Vercel
1. Upload this project folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Vercel should detect Vite automatically.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Click **Deploy**.

## Customisation
- Main page content and navigation: `src/main.jsx`
- Colours, typography and responsive layout: `src/styles.css`
- Project uses no database or environment variables.

## Notes
- The interviewee and member details are based on the supplied PDF. The original headshots and meeting photographs were not available as separate source image files, so the website uses designed placeholders rather than inventing photographs.
- The legal and religious content is presented as an educational summary of the supplied assignment. Review legal dates and rulings with authoritative sources before public reliance.
