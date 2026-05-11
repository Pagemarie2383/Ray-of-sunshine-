# Ray-of-sunshine-

## Faith That Flows — Pink & Gold Profile Overlay Prompt

Use this prompt to generate a **faith-based kawaii social profile overlay** inspired by the style reference (left image), while using the **provided portrait photo** (right image) as the profile picture.

### Main Prompt
Create a faith-based Instagram profile overlay in a dreamy kawaii style, inspired by glossy pastel sticker art and soft 3D details. Use a pink-and-gold brand palette with accents of cream, blush, champagne gold, and soft white glow. Place the provided portrait photo in the profile-picture circle area, preserving the person’s face clearly and naturally.

Design theme: “Faith That Flows.” Include uplifting Christian-inspired decorative elements such as subtle crosses, doves, tiny hearts, flowing ribbon shapes, sparkles, stars, clouds, pearls, and light rays. Add elegant speech bubbles with short phrases like “Faith That Flows,” “Grace wins,” “Chosen & Loved,” and “Walk by Faith.”

Layout should feel layered and immersive, with bow-like ornaments and glossy frame elements around the profile picture, but keep readability high for profile details. Add gentle bokeh, shimmering gold trim, and soft pink gradients. Make the interface cute, feminine, polished, and joyful.

Style keywords: kawaii, glossy, pastel, sticker-style UI, soft 3D, dreamy, sparkly, high detail, social media overlay.

### Negative Prompt
Do not distort the face, do not add extra limbs, no text glitches, no warped eyes, no low-resolution artifacts, no harsh dark shadows, no gothic or horror elements, no clutter that blocks profile text, no watermarks, no logos.

### Suggested Palette
- Blush Pink: `#F7B6D2`
- Rose Pink: `#E97BAE`
- Soft Cream: `#FFF5E9`
- Champagne Gold: `#D9B56D`
- Rich Gold Accent: `#C99A2E`
- Glow White: `#FFFDF8`

## Faith-Based Overlay Starter Code (HTML/CSS)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Faith That Flows Overlay</title>
  <style>
    :root {
      --blush: #F7B6D2;
      --rose: #E97BAE;
      --cream: #FFF5E9;
      --gold: #D9B56D;
      --gold-deep: #C99A2E;
      --white-glow: #FFFDF8;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background:
        radial-gradient(circle at 20% 20%, #ffd9ea 0%, transparent 35%),
        radial-gradient(circle at 80% 80%, #ffe7ba 0%, transparent 40%),
        linear-gradient(145deg, var(--blush), #fce8f3 40%, var(--cream));
      font-family: "Poppins", sans-serif;
    }

    .card {
      width: min(92vw, 420px);
      border-radius: 28px;
      padding: 20px;
      background: linear-gradient(180deg, rgba(255,255,255,.75), rgba(255,245,233,.9));
      border: 2px solid rgba(201,154,46,.45);
      box-shadow: 0 18px 45px rgba(233,123,174,.25), inset 0 0 0 1px rgba(255,255,255,.7);
      position: relative;
      overflow: hidden;
    }

    .card::before {
      content: "";
      position: absolute;
      inset: -40% -10% auto;
      height: 220px;
      background: radial-gradient(circle, rgba(255,255,255,.7), transparent 60%);
      pointer-events: none;
    }

    .title {
      margin: 0 0 14px;
      text-align: center;
      color: var(--gold-deep);
      font-weight: 700;
      letter-spacing: .4px;
      text-shadow: 0 1px 0 #fff;
    }

    .profile-wrap {
      display: grid;
      place-items: center;
      position: relative;
      margin-bottom: 14px;
    }

    .halo {
      width: 170px;
      height: 170px;
      border-radius: 50%;
      background: conic-gradient(from 20deg, #ffe8a8, #ffd07b, #ffe8a8);
      padding: 6px;
      box-shadow: 0 0 20px rgba(217,181,109,.5);
    }

    .avatar {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      border: 4px solid var(--white-glow);
      display: block;
    }

    .badge {
      position: absolute;
      bottom: 8px;
      right: calc(50% - 95px);
      background: linear-gradient(135deg, var(--rose), var(--gold));
      color: white;
      font-size: .75rem;
      padding: 6px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,.65);
      box-shadow: 0 6px 12px rgba(0,0,0,.12);
    }

    .scripture {
      margin: 10px 0 0;
      text-align: center;
      color: #8f6b24;
      font-size: .92rem;
      line-height: 1.4;
    }

    .chips {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
    }

    .chip {
      font-size: .75rem;
      color: #9f4f78;
      background: #fff;
      border: 1px solid #f4c1da;
      border-radius: 999px;
      padding: 6px 10px;
    }
  </style>
</head>
<body>
  <section class="card" aria-label="Faith That Flows profile card">
    <h1 class="title">Faith That Flows ✨</h1>

    <div class="profile-wrap">
      <div class="halo">
        <!-- Replace with the right-side image filename -->
        <img class="avatar" src="profile.jpg" alt="Profile photo" />
      </div>
      <span class="badge">Chosen & Loved</span>
    </div>

    <p class="scripture">“For we walk by faith, not by sight.” — 2 Corinthians 5:7</p>

    <div class="chips">
      <span class="chip">💗 Grace Wins</span>
      <span class="chip">🌟 Walk by Faith</span>
      <span class="chip">🕊️ Faith That Flows</span>
    </div>
  </section>
</body>
</html>
```
