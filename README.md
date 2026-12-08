<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kalkulator Titik Didih Larutan</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: system-ui, sans-serif;
    background: #eef3f8;
    margin: 0;
    padding: 16px;
    color: #1f2937;
  }
  .card {
    max-width: 520px;
    margin: 0 auto;
    background: #fff;
    border-radius: 14px;
    padding: 20px;
    box-shadow: 0 4px 16px rgba(0,0,0,.08);
  }
  h1 { font-size: 1.3rem; margin: 0 0 4px; }
  p.sub { margin: 0 0 16px; color: #6b7280; font-size: .9rem; }
  label { display: block; margin: 12px 0 4px; font-weight: 600; font-size: .9rem; }
  input, select {
    width: 100%;
    padding: 10px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 1rem;
  }
  .row { display: flex; gap: 10px; }
  .row > div { flex: 1; }
  button {
    width: 100%;
    margin-top: 18px;
    padding: 12px;
    border: 0;
    border-radius: 8px;
    background: #2563eb;
    color: #fff;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
  }
  button:hover { background: #1d4ed8; }
  #hasil {
    margin-top: 18px;
    background: #f0f9ff;
    border-left: 4px solid #2563eb;
    border-radius: 8px;
    padding: 14px;
    display: none;
    line-height: 1.7;
    font-size: .95rem;
  }
  #hasil .besar { font-size: 1.4rem; font-weight: 700; color: #1d4ed8; }
  .error { color: #b91c1c; font-weight: 600; }
  .hide { display: none; }
</style>
</head>
<body>
<div class="card">
  <h1>🌡️ Titik Didih Larutan</h1>
  <p class="sub">Kenaikan titik didih: ΔTb = Kb × m × i</p>

  <label for="pelarut">Pelarut</label>
  <select id="pelarut"></select>

  <label for="zat">Zat terlarut</label>
  <select id="zat"></select>

  <div id="custom" class="hide">
    <div class="row">
      <div>
        <label for="mrCustom">Mr zat</label>
        <input type="number" id="mrCustom" min="0" step="any" placeholder="mis. 180">
      </div>
      <div>
        <label for="nCustom">Jumlah ion (n)</label>
        <input type="number" id="nCustom" min="1" step="1" value="1">
      </div>
    </div>
  </div>

  <div class="row">
    <div>
      <label for="massaZat">Massa zat (gram)</label>
      <input type="number" id="massaZat" min="0" step="any" value="18">
    </div>
    <div>
      <label for="massaPelarut">Massa pelarut (gram)</label>
      <input type="number" id="massaPelarut" min="0" step="any" value="500">
    </div>
  </div>

  <div id="alfaWrap" class="hide">
    <label for="alfa">Derajat ionisasi (α), 0–1</label>
    <input type="number" id="alfa" min="0" max="1" step="0.01" value="1">
  </div>

  <button id="hitung">Hitung</button>
  <div id="hasil"></div>
</div>

<script>
  // Data pelarut: Kb (°C kg/mol) dan titik didih murni (°C)
  const pelarut = {
    air:      { nama: "Air",           kb: 0.52, tb: 100.0 },
    etanol:   { nama: "Etanol",        kb: 1.22, tb: 78.4 },
    benzena:  { nama: "Benzena",       kb: 2.53, tb: 80.1 },
    asetat:   { nama: "Asam asetat",   kb: 3.07, tb: 118.1 },
    kloroform:{ nama: "Kloroform",     kb: 3.63, tb: 61.2 }
  };

  // Data zat terlarut: Mr dan jumlah ion (n); n = 1 berarti nonelektrolit
  const zat = {
    glukosa: { nama: "Glukosa (C6H12O6)", mr: 180,  n: 1 },
    sukrosa: { nama: "Sukrosa (C12H22O11)", mr: 342, n: 1 },
    urea:    { nama: "Urea (CO(NH2)2)",   mr: 60,   n: 1 },
    nacl:    { nama: "NaCl",              mr: 58.5, n: 2 },
    cacl2:   { nama: "CaCl2",             mr: 111,  n: 3 },
    custom:  { nama: "Lainnya (isi sendiri)", mr: 0, n: 1 }
  };

  const $ = id => document.getElementById(id);

  // Isi dropdown
  for (const k in pelarut) $("pelarut").add(new Option(pelarut[k].nama, k));
  for (const k in zat) $("zat").add(new Option(zat[k].nama, k));

  // Atur tampilan input sesuai zat yang dipilih
  function aturForm() {
    const dipilih = $("zat").value;
    $("custom").classList.toggle("hide", dipilih !== "custom");
    const n = dipilih === "custom" ? Number($("nCustom").value) : zat[dipilih].n;
    $("alfaWrap").classList.toggle("hide", n <= 1);
  }
  $("zat").addEventListener("change", aturForm);
  $("nCustom").addEventListener("input", aturForm);
  aturForm();

  function tampilError(pesan) {
    const h = $("hasil");
    h.style.display = "block";
    h.innerHTML = `<span class="error">${pesan}</span>`;
  }

  $("hitung").addEventListener("click", () => {
    const p = pelarut[$("pelarut").value];
    const kodeZat = $("zat").value;
    const z = zat[kodeZat];

    const mr = kodeZat === "custom" ? Number($("mrCustom").value) : z.mr;
    const n  = kodeZat === "custom" ? Number($("nCustom").value)  : z.n;
    const gramZat = Number($("massaZat").value);
    const gramPelarut = Number($("massaPelarut").value);
    const alfa = n > 1 ? Number($("alfa").value) : 0;

    if (!(mr > 0))          return tampilError("Mr zat harus lebih dari 0.");
    if (!(gramZat >= 0))    return tampilError("Massa zat tidak boleh negatif.");
    if (!(gramPelarut > 0)) return tampilError("Massa pelarut harus lebih dari 0.");
    if (!(n >= 1))          return tampilError("Jumlah ion minimal 1.");
    if (alfa < 0 || alfa > 1) return tampilError("Derajat ionisasi harus antara 0 dan 1.");

    // Perhitungan
    const mol = gramZat / mr;                      // mol zat terlarut
    const molalitas = mol / (gramPelarut / 1000);  // mol/kg pelarut
    const i = n > 1 ? 1 + (n - 1) * alfa : 1;      // faktor van't Hoff
    const deltaTb = p.kb * molalitas * i;          // kenaikan titik didih
    const tbLarutan = p.tb + deltaTb;              // titik didih larutan

    const f = (x, d = 3) => x.toFixed(d).replace(".", ",");

    $("hasil").style.display = "block";
    $("hasil").innerHTML = `
      Mol zat terlarut: <b>${f(mol, 4)} mol</b><br>
      Molalitas (m): <b>${f(molalitas)} mol/kg</b><br>
      Faktor van't Hoff (i): <b>${f(i, 2)}</b><br>
      Kb ${p.nama}: <b>${f(p.kb, 2)} °C kg/mol</b><br>
      ΔTb = ${f(p.kb, 2)} × ${f(molalitas)} × ${f(i, 2)} = <b>${f(deltaTb)} °C</b><br>
      Titik didih pelarut murni: <b>${f(p.tb, 1)} °C</b><br>
      Titik didih larutan:<br>
      <span class="besar">${f(tbLarutan)} °C</span>
    `;
  });
</script>
</body>
</html>
