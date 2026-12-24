# Christmas thank you card with a wedding flashback

One web page, `index.html`: a Christmas video, a flashback through the months, then a summer garden with the wedding photos.

1. **Add the video.** Name it `video.mp4` and upload it next to `index.html`. GitHub's website accepts files up to 25 MB. Use a real MP4 with H.264, not a renamed `.mov`, and remove its location data first. When you replace it, raise the number after `?v=` in `index.html`.
2. **Add photos.** Name them `1.jpg`, `2.jpg`, `3.jpg` ... and upload them to the `photos` folder. 10 to 20 photos, about 2000 pixels on the long side, loads well.
3. **Edit the words.** Open `index.html` and change the text under `EDIT YOUR CARD HERE`: video captions, months, note.
4. **Turn on the page.** Settings > Pages > Deploy from a branch, choose the branch and `/ (root)`, then Save.

Caption lines look like this (start second, end second, text):

    captions: [
      [0, 3, "Merry Christmas, everyone!"],
      [3, 7, "Thank you for coming to our wedding."],
    ]

To greet one guest by name, add `?to=Maria` to the page address.
