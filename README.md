# Brain Video Downloader

A lightweight static website for opening direct media-file URLs.

## Current scope
- Responsive mobile-friendly interface.
- Accepts direct HTTP/HTTPS media URLs.
- Opens the supplied URL so the browser or media host can handle playback/download.

## Important limitations
- This does not extract streams from YouTube or bypass platform restrictions.
- Use only media you own or are authorised to download.
- Some hosts prevent cross-origin downloads or require authentication. In those cases use the host's official download feature.
- This is a static frontend. It does not include a video-processing backend or file storage.

## Deploy with Netlify
1. Sign in to Netlify.
2. Choose **Add new site** → **Import an existing project**.
3. Connect GitHub and select `YRajesh89/brain-video-downloader`.
4. Use the repository root as the publish directory. No build command is required.
5. Deploy. Netlify will provide a public HTTPS URL.
