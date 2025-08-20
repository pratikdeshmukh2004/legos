# Storybook Deployment

This project can be deployed to Vercel to showcase the component library.

## Deployment Steps

### Option 1: Deploy via Vercel CLI

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy from project root**:
   ```bash
   vercel
   ```

### Option 2: Deploy via Vercel Dashboard

1. **Connect GitHub Repository**:
   - Go to [vercel.com](https://vercel.com)
   - Connect your GitHub account
   - Import this repository

2. **Configure Build Settings**:
   - Build Command: `npm run build-storybook`
   - Output Directory: `storybook-static`
   - Install Command: `npm install`

3. **Deploy**:
   - Click "Deploy" - Vercel will automatically build and deploy your Storybook

### Environment Configuration

The `vercel.json` file is already configured with:
- ✅ Build command: `npm run build-storybook`
- ✅ Output directory: `storybook-static`
- ✅ Install command: `npm install`

### Build Process

When deployed, Vercel will:
1. Install dependencies with `npm install`
2. Build Storybook with `npm run build-storybook`
3. Serve the static files from `storybook-static/`

### Local Testing

Before deploying, test the build locally:
```bash
npm run build-storybook
npx serve storybook-static
```

Your Storybook will be available at the provided Vercel URL after deployment.
