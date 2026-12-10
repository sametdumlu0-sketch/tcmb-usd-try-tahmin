# TCMB Aylık Verileri ile USD/TRY Tahmin Modeli

Bu projede 2020 Ocak - 2026 Aralık dönemine ait aylık TCMB makroekonomik verilerini inceleyip `usd_try` kuru için zaman serisi ve makine öğrenmesi tahmin modelleri kurdum.

## Dosya Yapısı

- `tcmb_aylik_veriler.csv` : 84 aylık faiz, fiyat endeksi, güven endeksi, rezerv, üretim ve döviz kuru verileri.
- `tcmb_kur_tahmin.ipynb` : Veri inceleme, eksik değer analizi, durağanlık ve mevsimsellik testleri, model karşılaştırmaları, 2026 test değerlendirmesi ve 2027 ilk yarı projeksiyon grafikleri.
- `usd_try_tahmin_2027.png` : 2020–2027 genel görünüm ve 2026–2027 Haziran aylık tahmin grafiği.
- `requirements.txt` : Projede kullandığım Python kütüphaneleri.

## Kurulum

Sanal ortam oluşturup gerekli paketleri kurmak için:

```bash
python -m venv .venv
```

Windows PowerShell için ortamı aktif etme:

```powershell
.venv\Scripts\Activate.ps1
```

Linux / macOS için:

```bash
source .venv/bin/activate
```

Paketleri yükleme:

```bash
pip install -r requirements.txt
```

Kurulumdan sonra `tcmb_kur_tahmin.ipynb` dosyasını Jupyter veya VS Code ile açıp hücreleri sırayla çalıştırabilirsiniz.

## Çalışma Özeti

- **Veri ve eksikler:** `konut_fiyat_endeksi` (2024-05 sonrası) ve `tuketici_fiyat_endeksi` (2026-01 sonrası) seri sonlarında boş olduğu için bunları yapay olarak doldurmadım. Kesintisiz gelen Yİ-ÜFE, faiz oranları, reel kesim güven endeksi ve gerçek yayın gecikmesine uygun 2 ay gecikmeli rezerv/İTO serilerini kullandım.
- **Sızıntı önleme:** `eur_try` ve `gbp_try` aynı ay içinde `usd_try` ile birlikte hareket ettiğinden doğrudan girdi olarak almadım; yalnızca gecikmeli EUR/USD çapraz kurunu ekledim.
- **Bölme ve modeller:** Veriyi kronolojik olarak Eğitim (2020-2024), Doğrulama (2025) ve Test (2026) şeklinde ayırdım. Aynı 1 ay ileri tahmin düzeninde `Naive` baz modele karşı `Holt-Winters`, `ARIMA`, `Ridge` ve `RandomForest` modellerini karşılaştırdım.
- **Sonuç ve projeksiyon:** Doğrulamada en düşük hatayı veren ARIMA modeli 2026 test yılında ortalama 0,09 TL hata verdi. Tüm seriyle yeniden eğittiğim modelde 2027 Ocak tahmini 51,37 TL, Haziran 2027 tahmini 54,44 TL çıktı; Holt-Winters tarafında ise Haziran 2027 tahmini 56,28 TL oldu.

## Tahmin Grafiği

![USD/TRY 2027 Tahmini](usd_try_tahmin_2027.png)
