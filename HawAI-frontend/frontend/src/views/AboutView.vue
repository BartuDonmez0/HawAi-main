<!-- src/views/AboutView.vue -->
<template>
  <div class="about-root">
    <!-- HERO -->
    <section class="hero container py-5 position-relative overflow-hidden">
      <div class="grid-bg" aria-hidden="true"></div>

      <div
        class="d-inline-flex align-items-center gap-2 badge-soft mb-3"
        data-bs-toggle="tooltip"
        title="Kaynak Merkezi"
      >
        <span class="dot"></span> KAYNAK MERKEZİ
      </div>

      <h1 class="display-5 fw-extrabold mb-3 heading reveal">
        HawAI — Sağlık İçin Akıllı Yardımcı
      </h1>
      <p class="lead body-text mb-4 col-lg-8 reveal">
        HawAI, sağlıkla ilgili konularda
        <strong>danışmanlık amaçlı</strong> bilgi sunar. Tanı koymaz; acil
        durumlar için <strong>112</strong>. Modern arayüz, gizlilik odaklı
        tasarım.
      </p>

      <div class="d-flex flex-wrap gap-3 reveal">
        <router-link to="/" class="btn btn-success btn-lg"
          >Sohbete Başla</router-link
        >
        <router-link to="/developers" class="btn btn-outline-success btn-lg"
          >Ekibi Gör</router-link
        >
        <button
          class="btn btn-soft-success btn-lg"
          data-bs-toggle="modal"
          data-bs-target="#goal3Modal"
        >
          Hedef 3 (Sağlık) Detayları
        </button>
      </div>
    </section>

    <!-- SAYAÇLAR -->
    <section class="container py-4">
      <div class="row g-3">
        <div class="col-6 col-lg-3">
          <div class="stat-card reveal">
            <div class="stat-value"><span ref="c0">0</span>+</div>
            <div class="stat-label">Aktif Kullanıcı</div>
          </div>
        </div>
        <div class="col-6 col-lg-3">
          <div class="stat-card reveal">
            <div class="stat-value"><span ref="c1">0</span> sn</div>
            <div class="stat-label">Ortalama Yanıt</div>
          </div>
        </div>
        <div class="col-6 col-lg-3">
          <div class="stat-card reveal">
            <div class="stat-value"><span ref="c2">0</span>%</div>
            <div class="stat-label">Memnuniyet</div>
          </div>
        </div>
        <div class="col-6 col-lg-3">
          <div class="stat-card reveal">
            <div class="stat-value"><span ref="c3">0</span></div>
            <div class="stat-label">Güvenlik Kontrolleri</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ÖNE ÇIKANLAR -->
    <section class="container py-5">
      <h2 class="section-title reveal">Öne Çıkanlar</h2>
      <div class="row g-4 mt-1">
        <div class="col-md-4">
          <div class="feature-card reveal">
            <div class="icon-wrap">
              <svg
                viewBox="0 0 24 24"
                width="28"
                height="28"
                fill="currentColor"
                aria-hidden="true"
              >
                <path
                  d="M12 3a9 9 0 100 18 9 9 0 000-18zm1 13h-2v-2h2v2zm0-4h-2V7h2v5z"
                />
              </svg>
            </div>
            <h3>Güvenli Bilgilendirme</h3>
            <p>
              Sorulara rehberlik odaklı, güvenli ve kaynak duyarlı açıklamalar.
            </p>
            <button
              class="link-btn"
              data-bs-toggle="popover"
              data-bs-placement="top"
              data-bs-content="HawAI riskli durumlarda acile yönlendirir; tanı koymaz."
            >
              Daha fazla
            </button>
          </div>
        </div>
        <div class="col-md-4">
          <div class="feature-card reveal">
            <div class="icon-wrap">
              <svg
                viewBox="0 0 24 24"
                width="28"
                height="28"
                fill="currentColor"
              >
                <path
                  d="M12 1a9 9 0 00-9 9v5a4 4 0 004 4h10a4 4 0 004-4v-5a9 9 0 00-9-9zM8 20a2 2 0 01-2-2v-5a6 6 0 1112 0v5a2 2 0 01-2 2H8z"
                />
              </svg>
            </div>
            <h3>Gizlilik Öncelikli</h3>
            <p>
              Veri minimizasyonu ve istemci tarafı kontrolleri ile mahremiyet.
            </p>
            <button
              class="link-btn"
              data-bs-toggle="popover"
              data-bs-placement="top"
              data-bs-content="Kişisel veriler mümkün olduğunca az işlenir; hassas bilgiler maskeleme ile korunur."
            >
              Daha fazla
            </button>
          </div>
        </div>
        <div class="col-md-4">
          <div class="feature-card reveal">
            <div class="icon-wrap">
              <svg
                viewBox="0 0 24 24"
                width="28"
                height="28"
                fill="currentColor"
              >
                <path d="M4 4h16v2H4V4zm0 7h10v2H4v-2zm0 7h16v2H4v-2z" />
              </svg>
            </div>
            <h3>Modern Arayüz</h3>
            <p>
              Vue 3 + Vite + Bootstrap 5 tabanlı hızlı ve erişilebilir deneyim.
            </p>
            <button
              class="link-btn"
              data-bs-toggle="popover"
              data-bs-placement="top"
              data-bs-content="Klavye erişilebilirliği, kontrast ve responsivite gözetildi."
            >
              Daha fazla
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- HAREKETE GEÇ -->
    <section class="container py-5">
      <h2 class="section-title reveal">Harekete Geç</h2>
      <div class="row g-4 mt-1">
        <div class="col-md-4">
          <div class="cta-card reveal">
            <div class="badge-soft">NE YAPABİLİRİM?</div>
            <h3>Kişisel Sağlık Hedefleri</h3>
            <p>
              Küçük alışkanlıklar: su tüketimi, yürüyüş, uyku düzeni. İlerlemeni
              kaydet.
            </p>
            <router-link to="/" class="btn btn-success btn-sm"
              >Hemen Başla</router-link
            >
          </div>
        </div>
        <div class="col-md-4">
          <div class="cta-card reveal">
            <div class="badge-soft">OKULLAR</div>
            <h3>Okuldaki Farkındalık</h3>
            <p>
              Sağlık kulübü, güncellemeler ve sınıf içi posterler—hazır
              içerikler.
            </p>
            <button
              class="btn btn-outline-success btn-sm"
              data-bs-toggle="modal"
              data-bs-target="#resourcesModal"
            >
              Kaynaklar
            </button>
          </div>
        </div>
        <div class="col-md-4">
          <div class="cta-card reveal">
            <div class="badge-soft">İŞ ORTAKLARI</div>
            <h3>Kurumsal Destek</h3>
            <p>Çalışan sağlığı için seminer, bülten ve anket paketleri.</p>
            <button
              class="btn btn-outline-success btn-sm"
              data-bs-toggle="toast"
              data-bs-target="#ctaToast"
            >
              Bizimle İletişime Geç
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- YOL HARİTASI -->
    <section class="container py-5">
      <h2 class="section-title reveal">Yol Haritası</h2>
      <div class="timeline reveal">
        <div class="t-item">
          <div class="t-dot"></div>
          <div class="t-card">
            <h4>v0.1 — Temel Sohbet</h4>
            <p>Güvenli yanıtlar, hızlı arayüz, temel yönlendirmeler.</p>
          </div>
        </div>
        <div class="t-item">
          <div class="t-dot"></div>
          <div class="t-card">
            <h4>v0.2 — İçerik Havuzu</h4>
            <p>
              Makale özetleri, görsel afişler, hızlı bilgilendirme kartları.
            </p>
          </div>
        </div>
        <div class="t-item">
          <div class="t-dot"></div>
          <div class="t-card">
            <h4>v0.3 — Kurumsal Paket</h4>
            <p>
              Okullar ve iş ortakları için özelleştirilebilir içerik setleri.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- MODALLAR -->
    <teleport to="body">
      <!-- HEDEF 3 MODAL -->
      <div
        class="modal fade"
        id="goal3Modal"
        tabindex="-1"
        aria-labelledby="goal3Title"
        aria-hidden="true"
      >
        <div class="modal-dialog modal-dialog-centered modal-xl">
          <div class="modal-content modal-surface">
            <div class="modal-header border-0">
              <h2 class="modal-title dev-title fs-2" id="goal3Title">
                Hedef 3 — Sağlık ve Kaliteli Yaşam
              </h2>
              <button
                type="button"
                class="btn-close"
                data-bs-dismiss="modal"
                aria-label="Kapat"
              ></button>
            </div>

            <div class="modal-body">
              <p class="dev-body mb-4">
                <strong
                  >Sağlıklı ve kaliteli yaşamı her yaşta güvence altına
                  almak.</strong
                >
                (Küresel Amaçlar 3 / 17)
              </p>

              <!-- Tam liste -->
              <div class="accordion" id="goal3Acc">
                <!-- 3.1 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g31h">
                    <button
                      class="accordion-button"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g31c"
                      aria-expanded="true"
                    >
                      3.1 — 2030’a kadar küresel anne ölüm oranının her 100.000
                      doğumda 70’in altına indirilmesi
                    </button>
                  </h2>
                  <div
                    id="g31c"
                    class="accordion-collapse collapse show"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>3.1.1 — Anne ölüm oranı</li>
                        <li>
                          3.1.2 — Uzman sağlık personeli katılımıyla yaptırılan
                          doğumların oranı
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.2 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g32h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g32c"
                    >
                      3.2 — 2030’a kadar yenidoğan ve 5 yaş altı çocukların
                      önlenebilir ölümlerinin sona erdirilmesi
                    </button>
                  </h2>
                  <div
                    id="g32c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>3.2.1 — 5 yaş altı ölüm hızı</li>
                        <li>3.2.2 — Neonatal (yenidoğan) ölüm hızı</li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.3 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g33h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g33c"
                    >
                      3.3 — 2030’a kadar AIDS, tüberküloz, sıtma ve ihmal edilen
                      tropikal hastalıkların sona erdirilmesi; hepatit, su
                      yoluyla bulaşan ve diğer bulaşıcı hastalıklarla mücadele
                    </button>
                  </h2>
                  <div
                    id="g33c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.3.1 — Cinsiyet, yaş ve önemli gruplara göre enfekte
                          olmamış her 1000 kişiye düşen HIV’e yeni yakalananlar
                        </li>
                        <li>3.3.2 — 1000 kişi başına tüberküloz insidansı</li>
                        <li>3.3.3 — 1000 kişi başına sıtma insidansı</li>
                        <li>3.3.4 — 100.000 kişi başına Hepatit B insidansı</li>
                        <li>
                          3.3.5 — İhmal edilen tropikal hastalıklara karşı
                          müdahaleler gerektiren kişi sayısı
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.4 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g34h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g34c"
                    >
                      3.4 — Bulaşıcı olmayan hastalıklardan kaynaklanan erken
                      ölümlerin üçte bir oranında azaltılması; akıl ve ruh
                      sağlığının geliştirilmesi
                    </button>
                  </h2>
                  <div
                    id="g34c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.4.1 — KVS, kanser, diyabet ve KSH’a bağlı ölüm oranı
                        </li>
                        <li>3.4.2 — İntihar ölüm hızı</li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.5 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g35h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g35c"
                    >
                      3.5 — Uyuşturucu ve alkol dahil madde bağımlılığının
                      önlenmesi ve tedavisinin güçlendirilmesi
                    </button>
                  </h2>
                  <div
                    id="g35c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.5.1 — Madde kullanımına bağlı hastalıkların tedavi
                          kapsamı (farmakolojik, psikososyal, rehabilitasyon ve
                          sonrası)
                        </li>
                        <li>
                          3.5.2 — Alkolün zararlı kullanımı (15+ kişi başına,
                          yılda litre saf alkol)
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.6 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g36h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g36c"
                    >
                      3.6 — Karayolu trafik kazalarından kaynaklanan küresel
                      ölüm ve yaralanmaların azaltılması
                    </button>
                  </h2>
                  <div
                    id="g36c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.6.1 — Karayolu trafik kazaları nedeniyle ölüm oranı
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.7 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g37h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g37c"
                    >
                      3.7 — Cinsel sağlık ve aile planlamasını da kapsayan üreme
                      sağlığı hizmetlerine, bilgi ve eğitime evrensel erişim
                    </button>
                  </h2>
                  <div
                    id="g37c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.7.1 — Üreme çağındaki (15–49) kadınların modern
                          yöntemlerle aile planlaması ihtiyacını karşılama oranı
                        </li>
                        <li>
                          3.7.2 — 10–14 ve 15–19 yaş gruplarında, 1000 kadın
                          başına adölesan doğurganlık hızı
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.8 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g38h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g38c"
                    >
                      3.8 — Evrensel sağlık güvencesi (finansal riskten korunma,
                      temel hizmetlere ve güvenli ilaç/aşıya erişim)
                    </button>
                  </h2>
                  <div
                    id="g38c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.8.1 — Temel sağlık hizmetlerinin kapsamı
                          (üreme/anne/çocuk sağlığı, bulaşıcı–bulaşıcı olmayan
                          hastalıklar ve hizmet kapasitesi)
                        </li>
                        <li>
                          3.8.2 — 1000 kişi başına sağlık sigortası veya kamu
                          sağlık sisteminden yararlanan sayısı
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.9 -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g39h">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g39c"
                    >
                      3.9 — Zararlı kimyasallar ile hava, su ve toprak
                      kirliliğinin sağlık etkilerinin azaltılması
                    </button>
                  </h2>
                  <div
                    id="g39c"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.9.1 — Hanehalkı ve çevre havası kirliliğine bağlı
                          ölüm oranı
                        </li>
                        <li>
                          3.9.2 — Güvenilir olmayan su/sağlık hizmetleri ve
                          hijyen eksikliğine bağlı ölüm oranı
                        </li>
                        <li>3.9.3 — Kasıtsız zehirlenmeye bağlı ölüm oranı</li>
                      </ul>
                    </div>
                  </div>
                </div>

                <!-- 3.a / 3.b / 3.c / 3.d -->
                <div class="accordion-item">
                  <h2 class="accordion-header" id="g3x">
                    <button
                      class="accordion-button collapsed"
                      type="button"
                      data-bs-toggle="collapse"
                      data-bs-target="#g3xc"
                    >
                      3.a — Tütün Kontrolü • 3.b — Aşı/İlaç Erişimi • 3.c —
                      Sağlık İşgücü • 3.d — Erken Uyarı ve Risk Yönetimi
                    </button>
                  </h2>
                  <div
                    id="g3xc"
                    class="accordion-collapse collapse"
                    data-bs-parent="#goal3Acc"
                  >
                    <div class="accordion-body">
                      <ul class="mb-0">
                        <li>
                          3.a.1 — 15+ bireylerde mevcut tütün kullanımının (yaşa
                          göre standartlaştırılmış) yaygınlığı
                        </li>
                        <li>
                          3.b.1 — Sürdürülebilir biçimde uygun fiyatlı
                          ilaç/aşılara erişimi olan nüfusun oranı
                        </li>
                        <li>
                          3.b.2 — Tıbbi araştırma ve temel sağlık sektörlerine
                          toplam net resmi kalkınma yardımı
                        </li>
                        <li>3.c.1 — Sağlık çalışanı yoğunluğu ve dağılımı</li>
                        <li>
                          3.d.1 — Uluslararası Sağlık Mevzuatı (UST) kapasitesi
                          ve sağlık acil durum hazırbulunuşluğu
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>
              </div>

              <p class="mt-4 small text-secondary mb-0">
                Tüm görselleri Kaynak Merkezi’nden bilgisayarınıza
                indirebilirsiniz. © 2025 Küresel Amaçlar
              </p>
            </div>

            <div class="modal-footer border-0">
              <button class="btn btn-outline-success" data-bs-dismiss="modal">
                Kapat
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- KAYNAKLAR MODAL -->
      <div
        class="modal fade"
        id="resourcesModal"
        tabindex="-1"
        aria-hidden="true"
      >
        <div class="modal-dialog modal-dialog-centered modal-lg">
          <div class="modal-content modal-surface">
            <div class="modal-header border-0">
              <h5 class="modal-title dev-title">Kaynak Merkezi</h5>
              <button
                type="button"
                class="btn-close"
                data-bs-dismiss="modal"
                aria-label="Kapat"
              ></button>
            </div>
            <div class="modal-body dev-body">
              <p>Posterler, PDF özetleri ve sunum şablonları tek yerde.</p>
              <ul class="mb-0 dev-list">
                <li>Okullar için farkındalık posterleri</li>
                <li>Kısa bilgilendirme PDF’leri</li>
                <li>Sunum ve bülten şablonları</li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <!-- CTA TOAST -->
      <div
        class="toast align-items-center text-white bg-success border-0 position-fixed end-0 bottom-0 m-3"
        id="ctaToast"
        role="alert"
        aria-live="assertive"
        aria-atomic="true"
      >
        <div class="d-flex">
          <div class="toast-body">
            İlgin için teşekkürler! Kısa süre içinde dönüş yapacağız.
          </div>
          <button
            type="button"
            class="btn-close btn-close-white me-2 m-auto"
            data-bs-dismiss="toast"
            aria-label="Close"
          ></button>
        </div>
      </div>
    </teleport>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from "vue";

/* Sayaç hedefleri */
const c0 = ref<HTMLSpanElement | null>(null);
const c1 = ref<HTMLSpanElement | null>(null);
const c2 = ref<HTMLSpanElement | null>(null);
const c3 = ref<HTMLSpanElement | null>(null);
const spans = [c0, c1, c2, c3];

const targets = [
  { elIndex: 0, value: 1200, duration: 1200, decimals: 0 },
  { elIndex: 1, value: 1.8, duration: 1000, decimals: 1 },
  { elIndex: 2, value: 96, duration: 1000, decimals: 0 },
  { elIndex: 3, value: 12, duration: 1000, decimals: 0 },
];

function animateValue(
  el: HTMLElement,
  to: number,
  duration = 1000,
  decimals = 0
) {
  const start = performance.now();
  const from = 0;
  function frame(now: number) {
    const p = Math.min(1, (now - start) / duration);
    const val = from + (to - from) * p;
    el.textContent = val.toFixed(decimals);
    if (p < 1) requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
}

onMounted(() => {
  // Bootstrap bileşenleri
  // @ts-ignore
  const bootstrap = (window as any).bootstrap;
  if (bootstrap?.Tooltip)
    document
      .querySelectorAll('[data-bs-toggle="tooltip"]')
      .forEach((el) => new bootstrap.Tooltip(el));
  if (bootstrap?.Popover)
    document
      .querySelectorAll('[data-bs-toggle="popover"]')
      .forEach((el) => new bootstrap.Popover(el));
  if (bootstrap?.Toast) {
    document.querySelectorAll('[data-bs-toggle="toast"]').forEach((btn) => {
      btn.addEventListener("click", () => {
        const target = (btn as HTMLElement).getAttribute("data-bs-target");
        if (!target) return;
        const el = document.querySelector(target) as HTMLElement | null;
        if (el) new bootstrap.Toast(el).show();
      });
    });
  }

  // Reveal
  const io = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add("revealed");
          io.unobserve(e.target);
        }
      });
    },
    { threshold: 0.12 }
  );
  document.querySelectorAll(".reveal").forEach((el) => io.observe(el));

  // Sayaçlar
  const statObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          targets.forEach((t) => {
            const el = spans[t.elIndex].value;
            if (el && !el.dataset.run) {
              el.dataset.run = "1";
              animateValue(el, t.value, t.duration, t.decimals);
            }
          });
          statObserver.disconnect();
        }
      });
    },
    { threshold: 0.2 }
  );
  const anyStat = document.querySelector(".stat-card");
  if (anyStat) statObserver.observe(anyStat);
});
</script>

<style scoped>
/* ===== THEME / KONTRAST & YEŞİL AKSAN ===== */
.about-root {
  --bs-primary: var(--brand-600);
  --bs-link-color: var(--brand-600);
  --bs-link-hover-color: var(--brand-700);
  --bs-focus-ring-color: rgba(34, 197, 94, 0.25);
  --bs-body-bg: var(--page-bg);
  --bs-body-color: var(--text-900);
  color: var(--text-900);
  background: var(--page-bg);
}
.about-root a {
  color: var(--brand-600);
}
.about-root a:hover {
  color: var(--brand-700);
}
.about-root p,
.about-root li {
  color: var(--text-700);
}

/* HERO */
.hero .heading {
  color: var(--text-900);
  text-shadow: 0 1px 1px rgba(0, 0, 0, 0.18);
}
.hero .body-text {
  color: var(--text-700);
  text-shadow: 0 1px 1px rgba(0, 0, 0, 0.12);
}

.badge-soft {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  border-radius: 999px;
  background: var(--brand-50);
  color: #065f46;
  border: 1px solid var(--brand-200);
  font-weight: 700;
  letter-spacing: 0.2px;
}
.badge-soft .dot {
  width: 8px;
  height: 8px;
  background: var(--brand-600);
  border-radius: 50%;
  box-shadow: 0 0 0 4px var(--brand-100);
}

.btn-soft-success {
  background: var(--brand-50);
  color: #065f46;
  border: 1px solid var(--brand-200);
}
.btn-soft-success:hover {
  background: var(--brand-100);
  color: #064e3b;
}

/* Dekoratif grid */
.grid-bg {
  position: absolute;
  inset: -5% -5% auto -5%;
  height: 65%;
  background-image: radial-gradient(
    rgba(34, 197, 94, 0.12) 1px,
    transparent 1px
  );
  background-size: 16px 16px;
  filter: blur(0.2px);
  pointer-events: none;
}

/* Sayaçlar */
.stat-card {
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: 16px;
  padding: 16px 14px;
  text-align: center;
}
.stat-value {
  font-size: 32px;
  font-weight: 800;
  letter-spacing: 0.3px;
  color: var(--text-900);
}
.stat-label {
  color: var(--text-700);
}

/* Bölüm başlıkları */
.section-title {
  font-weight: 800;
  color: var(--text-900);
  margin-bottom: 12px;
}

/* Kartlar */
.feature-card,
.cta-card {
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: 16px;
  padding: 18px;
}
.feature-card {
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}
.feature-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 30px rgba(0, 0, 0, 0.12);
}
.feature-card .icon-wrap {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: var(--brand-50);
  color: var(--brand-600);
  border: 1px solid var(--brand-200);
  margin-bottom: 10px;
}
.feature-card h3,
.cta-card h3 {
  font-weight: 700;
  color: var(--text-900);
}
.feature-card p,
.cta-card p {
  color: var(--text-700);
}
.link-btn {
  border: 0;
  background: transparent;
  color: var(--brand-600);
  padding: 0;
  font-weight: 700;
}
.link-btn:hover {
  color: var(--brand-700);
}

/* Timeline */
.timeline {
  position: relative;
  margin-top: 8px;
}
.timeline::before {
  content: "";
  position: absolute;
  left: 14px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--border);
}
.t-item {
  display: flex;
  gap: 14px;
  margin-bottom: 16px;
}
.t-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--brand-600);
  margin-top: 6px;
  box-shadow: 0 0 0 6px var(--brand-100);
}
.t-card {
  flex: 1;
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: 10px;
  padding: 10px 12px;
}
.t-card h4 {
  font-weight: 700;
  color: var(--text-900);
  margin: 0 0 4px;
}
.t-card p {
  color: var(--text-700);
  margin: 0;
}

/* Modal yüzeyi */
.modal-surface {
  background: var(--surface);
  color: var(--text-900);
  border: 1px solid var(--border);
  border-radius: 16px;
}
.dev-title {
  color: var(--text-900);
}
.dev-body,
.dev-list {
  color: var(--text-700);
}

/* Akordeon: MAVİ → YEŞİL, okunaklı */
.about-root .accordion {
  --bs-accordion-color: var(--text-900);
  --bs-accordion-bg: var(--surface);
  --bs-accordion-border-color: var(--border);
  --bs-accordion-btn-color: var(--text-900);
  --bs-accordion-btn-bg: var(--surface);
  --bs-accordion-active-color: var(--text-900);
  --bs-accordion-active-bg: var(--brand-50);
  --bs-accordion-btn-focus-box-shadow: 0 0 0 0.25rem rgba(34, 197, 94, 0.25);

  /* ok ikonları yeşil */
  --bs-accordion-btn-icon: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 16 16'%3e%3cpath stroke='%2316a34a' stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M2 5l6 6 6-6'/%3e%3c/svg%3e");
  --bs-accordion-btn-active-icon: url(\"data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 16 16'%3e%3cpath stroke='%2316a34a' stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M14 11L8 5 2 11'/%3e%3c/svg%3e\");
}

/* Tooltip/Popover kontrastı */
.tooltip .tooltip-inner {
  background-color: var(--text-900);
  color: var(--page-bg);
}
.popover {
  border-color: var(--border);
  background: var(--surface);
  color: var(--text-900);
}

/* Reveal animasyonu */
.reveal {
  opacity: 0;
  transform: translateY(12px);
  transition: all 0.5s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.revealed {
  opacity: 1;
  transform: none;
}
</style>
