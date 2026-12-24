# GitHub Dosya Yöneticisi

Tek bir HTML dosyasından oluşan, tarayıcıda çalışan GitHub dosya yöneticisi. Bilgisayarınızdaki dosyaları reponuzla yan yana görür; yükleme, silme ve indirme işlemlerini git komutu kullanmadan yaparsınız.

Kurulum, derleme veya sunucu gerektirmez.

## Özellikler

- **İki panelli görünüm:** Solda bilgisayarınızdaki klasör, sağda GitHub reposu
- **Toplu işlem:** Birden fazla ekleme, güncelleme ve silme tek commit ile gönderilir
- **Sürükle-bırak:** Soldan sağa yükleme, sağdan sola indirme; işletim sisteminden dosya ve klasör bırakma
- **Hızlı işlemler:**
  - Sadece yeni ve boyutu değişmiş dosyaları yükleme
  - Seçili dosyaları veya tüm klasörü yükleme
  - Repodaki tüm dosyaları silinmek üzere işaretleme
- **Repo ve branch seçici:** Repolarınız arasında arama yapıp geçiş yapma
- **Hedef klasör:** Dosyaları reponun istediğiniz alt klasörüne yükleme
- **Yok sayma desenleri:** `node_modules`, `.git`, `__pycache__`, `*.pyc` gibi dosyaları atlama
- **Boş repo desteği:** Hiç commit'i olmayan repoda ilk commit'i oluşturma
- **İşlem akışı:** Her adımın günlüğünü izleme ve kopyalama

## Gereksinimler

- Güncel bir **Chrome** veya **Edge** (yerel klasör paneli ve indirme için File System Access API gerekir)
- İnternet bağlantısı
- Bir GitHub **Personal Access Token**

Diğer tarayıcılarda yerel klasör paneli çalışmaz; dosyalar "Dosya seç" veya sürükle-bırak ile yüklenebilir.

## Kurulum

1. `github-dosya-yoneticisi.html` dosyasını indirin.
2. Chrome veya Edge ile açın.

## Token oluşturma

GitHub'da **Settings → Developer settings → Personal access tokens** bölümüne gidin.

| Token türü | Gerekli izin |
|---|---|
| Classic | `repo` |
| Fine-grained | İlgili repolar için **Contents: Read and write** |

`.github/workflows/` altındaki dosyaları ekleyecek veya değiştirecekseniz ayrıca workflow izni gerekir (classic: `workflow`, fine-grained: **Workflows: Read and write**).

## Kullanım

1. Token, repo sahibi (owner) ve repo adını girip **Bağlan**'a basın. Branch boş bırakılırsa varsayılan branch kullanılır.
2. Sol panelden **Klasör seç** ile çalışacağınız klasörü açın.
3. Yapmak istediğiniz işlemi hazırlayın:

| İşlem | Nasıl yapılır |
|---|---|
| Yükleme | Dosyaları işaretleyip **→ Ekle**, sağ panele sürükleme veya hızlı işlem düğmeleri |
| Silme | Sağ panelde dosya veya klasörleri işaretleme |
| İndirme | Sağ panelde işaretleyip **↓ İndir** ya da sol panele sürükleme |

4. **Bekleyen değişiklikler** bölümünü kontrol edin, commit mesajını yazın.
5. **Commit & Push**'a basın.

Commit gönderilene kadar repoda hiçbir şey değişmez.

## Config dosyası

**Config dosyası oluştur** düğmesi, bağlantı bilgilerini `ghfm-config.json` olarak indirir. Başka bir bilgisayarda **Config dosyası yükle** ile alanları doldurabilirsiniz.

```json
{
  "token": "ghp_...",
  "owner": "kullanici-adi",
  "repo": "repo-adi",
  "branch": "main"
}
```

## ⚠️ Dikkat edilmesi gerekenler

- **İndirmeden sonra işaretleri temizleyin.** Sağ paneldeki onay kutuları hem indirme hem silme seçimi için kullanılır. İndirdiğiniz dosyalar "Silinecek" olarak sayılmaya devam eder.
- **Branch zorla güncellenir (`force: true`).** Siz bağlandıktan sonra başka bir yerden commit atıldıysa, o değişiklikler kaybolabilir. Commit'ten önce **↻** ile listeyi yenileyin. Yenileme, silme işaretlerini sıfırlar.
- **Çok büyük repolarda kullanmayın.** "Liste kısaltılmış" uyarısı görürseniz commit göndermeyin; listede görünmeyen dosyalar repodan silinir.
- **"Sadece yenileri yükle" boyuta bakar.** İçeriği değişmiş ama boyutu aynı kalmış dosyalar atlanır.
- **Dosya izinleri korunmaz.** Yüklenen veya güncellenen dosyalar normal dosya (`100644`) olarak kaydedilir; çalıştırma izni kaybolur.

## Güvenlik

- Token yalnızca `api.github.com` adresine gönderilir.
- Token, tarayıcının `localStorage` alanında ve config dosyasında **şifrelenmeden** saklanır. Ortak bilgisayarda işiniz bitince **localStorage temizle**'ye basın ve config dosyasını silin.
- `ghfm-config.json` dosyasını **asla repoya yüklemeyin**. Varsayılan yok sayma listesinde bulunmaz; yüklediğiniz klasörün içinde tutmayın.
- HTML dosyasını bir web sunucusunda yayınlarsanız yanına config dosyası koymayın.
- Token'a yalnızca gerekli izinleri ve bir son kullanma tarihi verin.

## Teknik bilgiler

- Saf HTML, CSS ve JavaScript; harici kütüphane yok (yazı tipleri Google Fonts'tan yüklenir)
- Commit işlemleri GitHub Git Data API ile yapılır (blob → tree → commit → ref)
- Boş repoda ilk commit için Contents API kullanılır
