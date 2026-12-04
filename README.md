# Qqr
batch sticker scanner 

<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Batch Column Extractor & QR Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body { font-family: sans-serif; padding: 15px; max-width: 650px; margin: auto; }
    .controls { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 12px; }
    .crop-settings { background: #f4f4f4; padding: 10px; border-radius: 6px; margin-bottom: 12px; font-size: 14px; }
    .crop-settings label { display: inline-block; margin-right: 10px; }
    input[type="number"] { width: 55px; }
    canvas { max-width: 100%; border: 1px solid #ccc; margin-top: 8px; display: block; }
    textarea { width: 100%; height: 90px; margin-top: 10px; font-family: monospace; }
    #qrcode { margin-top: 15px; }
    button { padding: 8px 14px; cursor: pointer; }
  </style>
</head>
<body>
  <h3>Batch Column Extractor & QR Generator</h3>

  <div class="controls">
    <div>
      <label>Gallery: </label>
      <input type="file" id="galleryInput" accept="image/*">
    </div>
    <div>
      <label>Camera: </label>
      <input type="file" id="cameraInput" accept="image/*" capture="environment">
    </div>
  </div>

  <div class="crop-settings">
    <strong>Rotation & Batch Column Crop (%):</strong><br><br>
    <label>Rotate:
      <select id="rotateDeg">
        <option value="0">0°</option>
        <option value="90" selected>90° CW (For Sideways Photo)</option>
        <option value="180">180°</option>
        <option value="270">270° CW</option>
      </select>
    </label><br><br>
    <label>Left %: <input type="number" id="cropX" value="55" min="0" max="95"></label>
    <label>Width %: <input type="number" id="cropW" value="22" min="5" max="100"></label>
    <label>Top %: <input type="number" id="cropY" value="25" min="0" max="95"></label>
    <label>Height %: <input type="number" id="cropH" value="70" min="5" max="100"></label>
    <button onclick="reprocess()">Re-Scan Crop</button>
  </div>

  <div id="status" style="color: blue; font-weight: bold;"></div>
  <div>
    <small>Cropped Preview (Sent to OCR):</small>
    <canvas id="previewCanvas"></canvas>
  </div>

  <textarea id="output" readonly placeholder="Extracted batches (pipe-separated)..."></textarea>
  <div id="qrcode"></div>

  <script>
    let currentImg = null;

    document.getElementById('galleryInput').addEventListener('change', loadFile);
    document.getElementById('cameraInput').addEventListener('change', loadFile);

    async function loadFile(e) {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.src = URL.createObjectURL(file);
      await img.decode();
      currentImg = img;
      reprocess();
    }

    async function reprocess() {
      if (!currentImg) return;
      const status = document.getElementById('status');
      status.innerText = "Processing... please wait.";

      const deg = parseInt(document.getElementById('rotateDeg').value, 10);
      const cropX = parseFloat(document.getElementById('cropX').value) / 100;
      const cropW = parseFloat(document.getElementById('cropW').value) / 100;
      const cropY = parseFloat(document.getElementById('cropY').value) / 100;
      const cropH = parseFloat(document.getElementById('cropH').value) / 100;

      // Step 1: Rotate full image onto offscreen canvas
      const rotCanvas = document.createElement('canvas');
      const rCtx = rotCanvas.getContext('2d');
      if (deg === 90 || deg === 270) {
        rotCanvas.width = currentImg.height;
        rotCanvas.height = currentImg.width;
      } else {
        rotCanvas.width = currentImg.width;
        rotCanvas.height = currentImg.height;
      }
      rCtx.translate(rotCanvas.width / 2, rotCanvas.height / 2);
      rCtx.rotate((deg * Math.PI) / 180);
      rCtx.drawImage(currentImg, -currentImg.width / 2, -currentImg.height / 2);

      // Step 2: Crop only the Batch column region
      const sx = Math.floor(rotCanvas.width * cropX);
      const sy = Math.floor(rotCanvas.height * cropY);
      const sw = Math.floor(rotCanvas.width * cropW);
      const sh = Math.floor(rotCanvas.height * cropH);

      const previewCanvas = document.getElementById('previewCanvas');
      previewCanvas.width = sw;
      previewCanvas.height = sh;
      const pCtx = previewCanvas.getContext('2d');
      pCtx.drawImage(rotCanvas, sx, sy, sw, sh, 0, 0, sw, sh);

      // Step 3: Grayscale & contrast enhancement for cleaner OCR
      const imgData = pCtx.getImageData(0, 0, sw, sh);
      const d = imgData.data;
      for (let i = 0; i < d.length; i += 4) {
        const gray = 0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2];
        const contrasted = gray > 135 ? 255 : (gray < 85 ? 0 : gray);
        d[i] = d[i + 1] = d[i + 2] = contrasted;
      }
      pCtx.putImageData(imgData, 0, 0);

      // Step 4: OCR with character whitelist
      try {
        const { data: { text } } = await Tesseract.recognize(previewCanvas, 'eng', {
          tessedit_char_whitelist: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'
        });

        const batches = extractBatches(text);
        const result = batches.join('|');

        document.getElementById('output').value = result;
        const qrDiv = document.getElementById('qrcode');
        qrDiv.innerHTML = '';

        if (result) {
          status.innerText = `Done! Found ${batches.length} batches.`;
          new QRCode(qrDiv, { text: result, width: 200, height: 200 });
        } else {
          status.innerText = "Batch not found. Adjust Rotation or Left/Width % and click 'Re-Scan Crop'.";
        }
      } catch (err) {
        status.innerText = "Error: " + err.message;
      }
    }

    function extractBatches(text) {
      // Normalize common OCR misreads (O->0 in numeric tail, I->1)
      const lines = text.toUpperCase().split(/\r?\n/);
      const results = [];

      for (let line of lines) {
        const cleaned = line.replace(/[^A-Z0-9]/g, '');
        const match = cleaned.match(/[A-Z][A-Z0-9]{2}[0-9OIS]{7}/);
        if (match) {
          let code = match[0];
          const prefix = code.slice(0, 3);
          const suffix = code.slice(3)
            .replace(/O/g, '0')
            .replace(/[IL]/g, '1')
            .replace(/S/g, '5');
          const normalized = prefix + suffix;
          if (/^[A-Z][A-Z0-9]{2}\d{7}$/.test(normalized)) {
            results.push(normalized);
          }
        }
      }
      return [...new Set(results)];
    }
  </script>
</body>
</html>

