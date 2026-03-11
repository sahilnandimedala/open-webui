# Fixes
This document records any errors encountered and the fixes applied during the build and testing phase.

## 1. NPM Install Peer Dependency Conflict
**Error:** `npm install` failed with an `ERESOLVE` error regarding `@tiptap/core` and `@tiptap/extension-bubble-menu`.
**Fix:** Run `npm install --legacy-peer-deps` to bypass strict peer dependency checks and allow the installation to proceed.

## 2. NPM Install Engine Strictness Error
**Error:** `npm install` failed with `EBADENGINE` because the local Node version is `v24` and the `package.json` specifies `"node": ">=18.13.0 <=22.x.x"`, with `engine-strict=true` set in `.npmrc`.
**Fix:** Modified `.npmrc` to set `engine-strict=false` so the build can proceed with Node v24.

## 3. Vite Build Error: pdfjs-dist resolution
**Error:** `npm run build` failed with `[commonjs--resolver] Failed to resolve entry for package "pdfjs-dist"`.
**Fix:** The local `node_modules/pdfjs-dist` directory was corrupted/incomplete (missing `pdf.mjs`). Users should clean `node_modules`, clear the cache, and perform a fresh `npm install --legacy-peer-deps`.
