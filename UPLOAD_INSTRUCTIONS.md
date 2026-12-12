# Video Upload Instructions - drive_video_3

## ✅ Completed Tasks

### 1. Video Download & Processing
- ✅ Downloaded video from: https://drive.google.com/file/d/1g8WPLFF__X4ckoGKY-h5KPllEqjXx_bp/view
- ✅ Original video: `drive_video_3.mp4` (19 MB, 1:21.08)
- ✅ Trimmed first 20 seconds: `drive_video_3_trimmed.mp4` (13 MB, 1:01.08)
- ✅ Trimmed file hash: `7e7d3e7c7e98c94b44b6be82d7f97a34`

### 2. Code Updates
- ✅ Added `driveVideo3` to `lib/media-urls.ts` (line 50):
  ```
  driveVideo3: `${BLOB_BASE}/video/drive-video-3.mp4?v=1`,
  ```
  
- ✅ Added video entry to `lib/website-projects-gallery.ts` (line 374):
  ```typescript
  {
    src: mediaUrls.driveVideo3,
    alt: "Video production örneği",
    title: "Video Production",
    description: "Profesyonel video üretimi",
    tags: ["Video"],
    aspect: "square",
    mediaType: "video",
    profileName: "Ajans 99",
    profileIcon: "video",
    country: "TR",
  }
  ```

## 🚀 Next Steps: Upload to R2 Storage

### Option 1: Using TypeScript Script (Recommended)
```bash
# Ensure .env.local has these variables:
# R2_ACCOUNT_ID=your_account_id
# R2_ACCESS_KEY_ID=your_access_key
# R2_SECRET_ACCESS_KEY=your_secret_key
# R2_BUCKET_NAME=ajans99
# R2_PUBLIC_URL=https://pub-d7ec1a8fa14f4570abdeff8e1cb2012e.r2.dev

# Then run:
npx tsx scripts/upload-to-r2.ts
# or for single file:
npx tsx << 'SCRIPT'
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { readFileSync, statSync } from 'fs';
import { config } from 'dotenv';
import { join } from 'path';

config({ path: join(process.cwd(), '.env.local') });

const r2Client = new S3Client({
  region: 'auto',
  endpoint: `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});

await r2Client.send(new PutObjectCommand({
  Bucket: process.env.R2_BUCKET_NAME || 'ajans99',
  Key: 'video/drive-video-3.mp4',
  Body: readFileSync('drive_video_3_trimmed.mp4'),
  ContentType: 'video/mp4',
  CacheControl: 'public, max-age=31536000, immutable',
}));

console.log('✅ Uploaded to R2');
SCRIPT
```

### Option 2: Using AWS CLI
```bash
aws s3 cp drive_video_3_trimmed.mp4 s3://ajans99/video/drive-video-3.mp4 \
  --endpoint-url https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com \
  --region auto
```

### Option 3: Using Cloudflare Dashboard
1. Go to your R2 bucket in Cloudflare
2. Navigate to `video/` folder
3. Upload `drive_video_3_trimmed.mp4` as `drive-video-3.mp4`

## 📋 Verification

After uploading, verify the URL works:
```bash
curl -I https://pub-d7ec1a8fa14f4570abdeff8e1cb2012e.r2.dev/video/drive-video-3.mp4
```

## 🧹 Cleanup

After successful upload, remove local files:
```bash
rm drive_video_3.mp4 drive_video_3_trimmed.mp4
```

