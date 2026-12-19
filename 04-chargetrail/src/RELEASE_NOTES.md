## ChargeTrail v2.0.3

### Startup and data persistence fixes

- Uses one persistent store under **Documents → ChargeTrail → Data**, independent of the EXE's folder. Settings displays the exact path.
- Migrates legacy AppData and packaged-launcher cache data, preserving the original files in MigrationBackups and preferring recorded measurements over an empty setup.
- Writes and verifies startup registration through the real Windows registry provider for the current user. This fixes cases where an older AppData copy kept starting after an update.
- Keeps hourly safety snapshots and a backup before Reset/Delete. If an initialized store loses its files and has no recoverable snapshot, an error is shown instead of silently creating an empty journal.
- Confirms that unplugging all USB input devices preserves device names, pinned cards and elapsed times. Reconnecting the same Windows device identity resumes the existing entry.
- Isolated integration tests no longer update the user's real startup registration.

### Validation

40 core checks and the Windows UI integration suite passed. Checks include USB removal/reconnection, legacy data selection, persistent reload, safety snapshots, damaged/missing-file recovery, reset/delete confirmation and background tracking. Full-process restart through the configured Windows startup command was also checked locally; an entire PC reboot was not automated.

### Download

Windows 10/11 x64 with .NET Framework 4.8. Download ChargeTrail.exe directly or extract ChargeTrail-windows-x64.zip. SHA256SUMS.txt contains checksums. No Python, .NET SDK or installer is needed.

Documents may be redirected to OneDrive by Windows; any folder synchronization is separate from the app. Time while the tracker process was stopped is not reconstructed or added to counters.

---

### Türkçe

Bu sürüm, açılışta eski EXE'nin çalışması ve farklı kayıt dosyasının okunması sorununu düzeltir.

- Kalıcı veriler **Belgeler → ChargeTrail → Data** altında tutulur; tam yol Ayarlar'da görünür.
- Eski AppData kayıtları ve yönlendirilmiş kopyaları korunarak taşınır. Boş başlangıç yerine ölçüm içeren dosya tercih edilir.
- Windows'un gerçek açılış kaydı yazılıp tekrar okunarak doğrulanır; eski EXE yolu güncellenir.
- Saatlik güvenlik yedekleri ve Sıfırla/Sil öncesi yedek eklendi. Kayıtlar bulunamadığında sessizce sıfırdan başlanmaz.
- USB'leri çıkarmak cihaz adlarını, kartları ve süreleri silmez. Aynı Windows kimliğiyle tekrar bağlanan cihaz eski kaydına döner.

40 kontrol ve arka plan/arayüz testleri geçti. Windows açılış komutuyla uygulamanın tamamen yeniden başlatılması sınandı; PC otomatik yeniden başlatılmadı. Uygulamanın çalışmadığı süreler eklenmez.
