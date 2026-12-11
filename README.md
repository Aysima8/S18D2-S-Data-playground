# Playground

İlk egzersiz, Derin Öğrenme’ye (Deep Learning) yumuşak bir giriş niteliğindedir.  
Bir sinir ağını simüle eden bir site olan **Tensorflow Playground** sayesinde, bir sinir ağında gerçekleşen işlemler hakkında daha iyi bir sezgi kazanacaksınız. Aynı zamanda bu araç, sinir ağlarının görsel bir temsilini sunarak haftanın geri kalanındaki konuları anlamanızı kolaylaştırmayı amaçlar.

`playground.ipynb` defterini `jupyter notebook` ile başlatın.

Windows'ta yerel çalıştırmak için Python 3.11 (64 bit) ile proje klasöründe şu komutları çalıştırın:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name playground-tf --display-name "Python 3.11 (Playground TensorFlow)"
```

Defterin kernel menüsünden **Python 3.11 (Playground TensorFlow)** ortamını seçin ve kerneli yeniden başlatıp hücreleri çalıştırın. VS Code'da **Select Kernel → Python Environments** altında `.venv\Scripts\python.exe` de seçilebilir.

`requirements.txt`, bu proje için TensorFlow 2.17.1, Keras 3.6.0 ve NumPy 1.26.4 sürümlerini sabitler. Genel Python ortamındaki paketler yerine `.venv` kullanılmalıdır. Yalnızca import satırını değiştirmek TensorFlow'un Windows DLL yükleme sorununu çözmez.

DLL hatasında **“Uygulama Denetimi ilkesi bu dosyayı engelledi”** yazıyorsa Windows, TensorFlow'un yerel bileşenlerini engelliyordur. Bu bilgisayarda `Microsoft-Windows-CodeIntegrity/Operational` günlüğündeki 3077 numaralı olaylar, Akıllı Uygulama Denetimi'nin `_dtypes.pyd`, `_pywrap_tf_session.pyd` ve `_tf_stack.pyd` dosyalarını engellediğini doğruladı. Paketleri yeniden kurmak bu engeli kaldırmaz. Bu koruma sistem genelinde etkilidir; ayar değişikliği yerine Colab da kullanılabilir. [Microsoft'un Akıllı Uygulama Denetimi açıklaması](https://support.microsoft.com/en-gb/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)

⚠️ **Uyarı (Disclaimer):** Birçok Derin Öğrenme (Deep Learning) challenge’ı için `Google Colab` ile çalışmak tavsiye edilir. Colab, çevrim içi bir Jupyter Notebook gibidir.

Bu ilk challenge için Colab’a henüz ihtiyacınız yok.

Ancak isterseniz, Colab’a aşina olmak için [buradaki](https://docs.google.com/document/d/1oU4pQbNxCfu5Rm1ANfIqgylZfExsTVrnMLdKZz4toig/edit?usp=sharing) eğitimimizi okuyabilirsiniz.  
Özellikle **`House Kaggle Competition Bis`** challenge’ı ve Derin Öğrenme’nin sonraki bölümleri için Colab’ı kullanmak isteyebilirsiniz.
