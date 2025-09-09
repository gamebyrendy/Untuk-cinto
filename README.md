<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>I Love You Heart — Julia</title>
<style>
  :root{
    --bg:#000; --text-pink:#ffccde; --accent:#ff9ab8;
  }
  html,body{height:100%;margin:0;background:var(--bg);display:flex;align-items:center;justify-content:center;font-family:Inter, "Segoe UI", Roboto, Arial, sans-serif}
  canvas{display:block; max-width:100%; height:auto}
  .wrap{position:relative;width:960px; max-width:96vw; aspect-ratio:4/5}
  .centerLabel{
    position:absolute;
    left:50%; top:50%;
    transform:translate(-50%,-50%);
    pointer-events:none;
    text-align:center;
    z-index:5;
  }
  .centerLabel h1{
    margin:0;
    font-size:clamp(34px,6vw,78px);
    color: white;
    letter-spacing:1px;
    text-shadow:0 6px 30px rgba(255,150,180,0.24), 0 2px 4px rgba(0,0,0,0.6);
    font-weight:800;
  }
  .centerLabel p{
    margin:6px 0 0;
    color: rgba(255,255,255,0.85);
    font-size:clamp(12px,1.6vw,16px);
    opacity:.85;
  }
  /* small footer note */
  .note{position:absolute; right:8px; bottom:8px; font-size:12px; color:#fff2; z-index:6}
</style>
</head>
<body>
  <div class="wrap">
    <canvas id="c"></canvas>
    <div class="centerLabel" aria-hidden="true">
      <h1>julia</h1>
      <p>I love you</p>
    </div>
    <div class="note">Made by Rendy & Les Komputer</div>
  </div>

<script>
/*
  Canvas heart-text renderer
  - Draws the heart parametric curve and places repeated text along multiple concentric offsets
  - Animates a subtle breathing + rotation for a lively effect
  Tweak: color, density, font-size via variables below
*/

const opts = {
  text: "I Love You",
  color: "#ffb6cf",          // main text color
  shadowColor: "#ff7aa3",   // glow
  baseFontSize: 18,         // base font size in px
  density: 420,             // how many text items around the contour (higher => denser)
  rings: 6,                 // how many concentric rings to draw (thickness)
  ringSpacing: 6,           // spacing (px) between rings
  wobble: 0.9               // amplitude of slight random offset
};

const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');

let W = 0, H = 0, DPR = Math.max(1, devicePixelRatio || 1);

function resize() {
  const box = canvas.parentElement.getBoundingClientRect();
  W = Math.floor(box.width);
  H = Math.floor(box.height);
  canvas.width = Math.round(W * DPR);
  canvas.height = Math.round(H * DPR);
  canvas.style.width = W + "px";
  canvas.style.height = H + "px";
  ctx.setTransform(DPR,0,0,DPR,0,0);
}
addEventListener('resize', resize, {passive:true});
resize();

// Heart parametric function (classic)
function heartPoint(t, scale=1){
  // t in [0, 2PI]
  // param eq: x = 16 sin^3 t; y = 13 cos t - 5 cos 2t - 2 cos 3t - cos 4t
  const s = Math.sin(t), c = Math.cos(t);
  const x = 16 * Math.pow(s,3);
  const y = 13*c - 5*Math.cos(2*t) - 2*Math.cos(3*t) - Math.cos(4*t);
  // normalize center/scale later
  return {x: x*scale, y: -y*scale}; // invert y to make heart point down
}

// precompute base contour scaled to canvas
function buildContour(res = opts.density){
  // compute scale to fit canvas nicely
  // heart x range [-16..16], y approx [-17..13], width ratio ~ 32, height ~30 -> we'll scale to fit 78% of smallest dim
  const pad = Math.min(W,H)*0.12;
  const usableW = W - pad*2;
  const usableH = H - pad*2;
  const scale = Math.min(usableW/32, usableH/30) * 0.95;
  // center
  const cx = W/2;
  const cy = H/2 + Math.min(H, W)*0.03; // slight shift up
  const pts = [];
  for(let i=0;i<res;i++){
    const t = (i/res) * Math.PI*2;
    const p = heartPoint(t, scale);
    pts.push({x: cx + p.x, y: cy + p.y, t});
  }
  return pts;
}

let contour = buildContour();
addEventListener('resize', () => { contour = buildContour(); });

// helper to draw one text with rotation
function drawText(txt, x, y, angle, fontSize, alpha=1){
  ctx.save();
  ctx.translate(x,y);
  ctx.rotate(angle);
  ctx.globalAlpha = alpha;
  // shadow glow
  ctx.fillStyle = opts.color;
  ctx.shadowColor = opts.shadowColor;
  ctx.shadowBlur = Math.max(6, fontSize*0.6);
  ctx.font = `600 ${fontSize}px "Poppins", "Segoe UI", sans-serif`;
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText(txt, 0, 0);
  ctx.restore();
}

// build ring offsets (radial offsets normal to curve)
function buildRingOffsets(baseContour, rings, spacing){
  // approximate normal by using neighbor points
  const out = [];
  const n = baseContour.length;
  for(let i=0;i<n;i++){
    const p = baseContour[i];
    const prev = baseContour[(i-1+n)%n];
    const next = baseContour[(i+1)%n];
    const dx = next.x - prev.x;
    const dy = next.y - prev.y;
    // normal (perp) normalized
    const len = Math.hypot(dx,dy) || 1;
    const nx = -dy / len;
    const ny = dx / len;
    const ringsPos = [];
    for(let r=0;r<rings;r++){
      const dist = (r - (rings-1)/2) * spacing; // center rings around contour
      ringsPos.push({x: p.x + nx*dist, y: p.y + ny*dist, t: p.t});
    }
    out.push(ringsPos);
  }
  return out; // out[length][rings]
}

// create initial offsets
let ringOffsets = buildRingOffsets(contour, opts.rings, opts.ringSpacing);

function animate(){
  // subtle breathing / rotation based on time
  const now = performance.now() / 1000;
  // clear
  ctx.clearRect(0,0,W,H);
  // optional global gentle background vignette
  const g = ctx.createLinearGradient(0,0,0,H);
  g.addColorStop(0, "rgba(0,0,0,0.0)");
  g.addColorStop(1, "rgba(0,0,0,0.45)");
  ctx.fillStyle = g;
  ctx.fillRect(0,0,W,H);

  // draw multiple rings of text; vary alpha & font size per ring for depth
  const rings = opts.rings;
  // compute spin & breathing
  const spin = Math.sin(now*0.45) * 0.03; // small rotation
  const breath = 1 + Math.sin(now*0.9)*0.02; // tiny scale
  // update contour scale a little by rebuilding quickly
  contour = buildContour();
  ringOffsets = buildRingOffsets(contour, rings, opts.ringSpacing * breath);

  const baseFont = opts.baseFontSize * (Math.min(W,H)/700) * (1 + Math.sin(now*0.6)*0.02);

  // Draw clockwise with layers to mimic photo density
  for(let ringIndex = 0; ringIndex < rings; ringIndex++){
    // outer rings more transparent
    const ringAlpha = 0.55 + 0.45 * (1 - Math.abs(ringIndex - (rings-1)/2) / (rings/2));
    const fontSize = baseFont * (1.0 + (1 - Math.abs(ringIndex - (rings-1)/2) / (rings/2)) * 0.85);
    // iterate contour
    const n = ringOffsets.length;
    for(let i=0;i<n;i++){
      const rp = ringOffsets[i][ringIndex];
      // small jitter per item for organic look
      const jitterX = (Math.sin(i*1.7 + now*3.1) + Math.cos(i*2.3 + now*2.2)) * opts.wobble * (ringIndex - rings/2) * 0.04;
      const jitterY = (Math.cos(i*1.9 + now*2.4) + Math.sin(i*2.7 + now*1.1)) * opts.wobble * (ringIndex - rings/2) * 0.04;
      // angle along tangent
      const next = ringOffsets[(i+1)%n][ringIndex];
      const dx = (next.x - rp.x);
      const dy = (next.y - rp.y);
      const angle = Math.atan2(dy, dx) + spin;
      // draw text
      drawText(opts.text, rp.x + jitterX, rp.y + jitterY, angle, fontSize, ringAlpha);
    }
  }

  // slight overlay glow to emulate photo highlight
  const glow = ctx.createRadialGradient(W*0.45, H*0.32, Math.min(W,H)*0.05, W*0.45, H*0.32, Math.min(W,H)*0.9);
  glow.addColorStop(0, "rgba(255,180,210,0.06)");
  glow.addColorStop(1, "rgba(0,0,0,0.0)");
  ctx.fillStyle = glow;
  ctx.fillRect(0,0,W,H);

  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);

// redraw on resize
addEventListener('resize', () => {
  resize();
  contour = buildContour();
  ringOffsets = buildRingOffsets(contour, opts.rings, opts.ringSpacing);
});
</script>
</body>
</html>
