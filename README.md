# peertube-replace-video-fix

An unofficial fix for a data-loss bug in [PeerTube](https://github.com/Chocobozzz/PeerTube) 9.0.1.

**The bug:** replacing a video's file with a damaged one could permanently delete the video.

**The fix:** PeerTube now checks that the new file can be read before it deletes the old one, and keeps the new file once it is saved in the database.

## Files

- [`peertube-replace-video-fix.patch`](peertube-replace-video-fix.patch): the fix and its regression test
- [`BUG_REPORT.md`](BUG_REPORT.md): the full bug report, with steps to reproduce

## Apply the patch

The patch was made for commit `fb27286dd22835cfb3ddf3ce98f71cd958e75259`. From a clone of PeerTube:

```bash
git am /path/to/peertube-replace-video-fix.patch
```

## Testing

- The new regression test passes with the fix and fails without it.
- PeerTube's 25 parameter checks for this feature pass.
- In PeerTube's existing `video-source.ts` tests, 12 pass and 7 fail in the test environment. The same 7 fail there without the fix.
- Not tested: object storage, and replacing files with transcoding enabled.

## Known limits

- A damaged file is refused with a general 500 error, not a clear message.
- A file that is only damaged later on may still be accepted.

## Credits and license

The bug was found and fixed with the help of an AI assistant (Claude). This project is not affiliated with PeerTube or Framasoft. The patch is a change to PeerTube, so it uses the same license, AGPL-3.0 (see [`LICENSE`](LICENSE)).
