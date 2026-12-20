// tema.js — Pengaturan identitas & tampilan dasar garasirc
const TEMA = {
  namaToko: "garasirc",
  slogan: "Katalog RC car & mini drone pilihan.",
  tahun: 2026,
  warnaAksen: "#E04F16",
  font: {
    display: "Space Grotesk",
    body: "Plus Jakarta Sans"
  }
};

// Otomatis terapkan ke elemen yang punya penanda wajib jika belum ditangani app.js
document.addEventListener("DOMContentLoaded", () => {
  const elNama = document.getElementById("namaToko");
  const elNamaKaki = document.getElementById("namaTokoKaki");
  const elSlogan = document.getElementById("slogan");
  const elTahun = document.getElementById("tahun");

  if (elNama) elNama.textContent = TEMA.namaToko;
  if (elNamaKaki) elNamaKaki.textContent = TEMA.namaToko;
  if (elSlogan) elSlogan.textContent = TEMA.slogan;
  if (elTahun) elTahun.textContent = TEMA.tahun;
});
