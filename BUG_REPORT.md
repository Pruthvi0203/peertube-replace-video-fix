# Replacing a video with an undecodable file permanently deletes the video

## Current behavior

When the file of an existing video is replaced with a file that has a valid header but cannot be decoded (for example an interrupted download), the current video files are lost.

- **Video with a generated thumbnail:** the request fails with a 500 error, but the old file has already been deleted and the new one is deleted too. The video is still "Published", and its file URL returns 404.
- **Video with a custom thumbnail:** the request succeeds with a 200, and the damaged file replaces the working one.

The cause seems to be in `doReplaceVideoSourceResumable()` (`server/core/controllers/api/videos/source.ts`):

1. The transaction that replaces the files in the database is committed.
2. `removeOldFiles()` deletes the old files.
3. `regenerateLocalVideoThumbnailsFromVideoIfNeeded()` throws because FFmpeg cannot decode the new file.
4. The `catch` block calls `rollbackLocalFile()`, which deletes the new file although the database already references it.

Any other error thrown after the commit also deletes the new file. This was confirmed by making `createVideoSource()` fail.

## Steps to reproduce

1. Enable `video_file.update.enabled`. Transcoding was disabled in this test.
2. Create a valid file and a damaged one:

   ```bash
   ffmpeg -f lavfi -i testsrc=size=640x360:rate=25:duration=5 -c:v libx264 -pix_fmt yuv420p -movflags +faststart good.mp4
   head -c 5000 good.mp4 > damaged.mp4
   ```

3. Upload `good.mp4` without a custom thumbnail, and check that it plays.
4. Replace the video file with `damaged.mp4`.
5. The request returns a 500 error, and the video file URL now returns 404.

For the second case, set a custom thumbnail in step 3. The replacement is then accepted.

## Expected behavior

The replacement is rejected and the current video files are kept.

## Environment

- PeerTube 9.0.1 (commit `fb27286dd22835cfb3ddf3ce98f71cd958e75259`), private local instance
- NodeJS 22.24.0
- FFmpeg 6.1.1
- Reproduced with the REST API

This bug was found, and the report written, with the help of an AI assistant (Claude).
