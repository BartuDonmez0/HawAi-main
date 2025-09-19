<template>
  <div class="container py-4 position-relative pb-5 home-root">
    <!-- Üst çubuk -->
    <div class="topbar d-flex align-items-center justify-content-between mb-3">
      <div class="d-flex align-items-center gap-2">
        <span class="status-pill" :class="health ? 'ok' : 'bad'">
          <span class="dot"></span>{{ health ? "Online" : "Offline" }}
        </span>
        <span class="welcome d-none d-sm-inline">HawAI’ye hoş geldiniz</span>
      </div>

      <div class="d-flex align-items-center gap-2">
        <button class="btn btn-soft" type="button" @click="clearChat">
          Temizle
        </button>

        <!-- TEK buton (fazladan <button> ve '>' kaldırıldı) -->
        <button
          class="btn btn-soft"
          :class="{ active: showSuggestions }"
          type="button"
          @click="toggleSuggestions"
          :aria-pressed="showSuggestions"
          :title="showSuggestions ? 'Önerileri gizle' : 'Önerileri göster'"
        >
          Öneriler
        </button>
      </div>
    </div>

    <!-- Mesaj yüzeyi -->
    <div ref="chatCardEl" class="card chat-surface glass shadow-sm mb-2">
      <div class="card-body messages" ref="messagesEl">
        <!-- Mesajlar + Gün ayraçları -->
        <template v-for="(it, i) in renderItems" :key="itemKey(it, i)">
          <div v-if="it.type === 'sep'" class="day-sep">
            <span class="day-chip">{{ it.label }}</span>
          </div>

          <div
            v-else
            class="msg-wrap fade-in"
            :style="{ animationDelay: it.msgIndex * 50 + 'ms' }"
          >
            <MessageBubble
              :text="it.m.text"
              :from="it.m.from"
              :tags="it.m.tags"
              :sources="it.m.sources"
            />
          </div>
        </template>

        <!-- Düşünme overlay -->
        <div v-if="isThinking" class="thinking-overlay">
          <div class="dots"><span></span><span></span><span></span></div>
          <div class="thinking-text">Düşünüyor…</div>
        </div>
      </div>

      <!-- Sona atla FAB -->
      <button
        v-show="showJump"
        class="jump-bottom"
        type="button"
        @click="scrollToBottom(true)"
        aria-label="Sona atla"
        title="Sona atla"
      >
        <svg
          viewBox="0 0 24 24"
          width="18"
          height="18"
          fill="currentColor"
          aria-hidden="true"
        >
          <path
            d="M12 4v12m0 0l-6-6m6 6l6-6M5 20h14"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </button>
    </div>

    <!-- Öneri chipleri (toggle ile aç/kapa) -->
    <div v-if="showSuggestions" class="suggestions-wrap mb-3">
      <div class="hint mb-2">Hızlı öneriler</div>
      <div class="suggestions">
        <button
          v-for="(s, i) in suggestions"
          :key="i"
          class="chip-btn"
          type="button"
          @click="handleSend(s)"
        >
          {{ s }}
        </button>
      </div>
    </div>

    <!-- Composer -->
    <div
      class="card shadow-sm composer-card"
      :class="{ 'sent-pulse': justSent }"
    >
      <div class="card-body composer-surface">
        <ChatBox :thinking="isThinking" @send="handleSend" />
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import {
  onMounted,
  onBeforeUnmount,
  computed,
  ref,
  watch,
  nextTick,
} from "vue";
import { useStore } from "vuex";
import MessageBubble from "../components/MessageBubble.vue";
import ChatBox from "../components/ChatBox.vue";

const store = useStore();

/* Vuex */
const messages = computed(() => store.state.messages);
const isThinking = computed<boolean>(
  () => (store.state as any).loading ?? (store.state as any).thinking ?? false
);
const health = computed<boolean>(() => {
  const h = (store.state as any).health;
  return typeof h?.reachable === "boolean" ? h.reachable : true;
});

/* Öneri chipleri */
const showSuggestions = ref(false);
const suggestions = ref<string[]>([
  "Bugün için sağlık ipucu ver",
  "Stresten kurtulmak için 3 öneri",
  "Uyku kalitesini nasıl artırırım?",
  "Kısa meditasyon rehberi",
  "Dengeli beslenme listesi öner",
]);
function toggleSuggestions() {
  showSuggestions.value = !showSuggestions.value;
  if (showSuggestions.value) {
    // alttaki bölümü görünür kıl
    setTimeout(() => window.scrollBy({ top: 200, behavior: "smooth" }), 50);
  }
}

/* Zaman damgaları (gün ayraçları için) */
const stamps = ref<number[]>([]);
function ensureStamps() {
  const len = messages.value?.length ?? 0;
  while (stamps.value.length < len) {
    const idx = stamps.value.length;
    const m: any = messages.value[idx];
    const ts = m?.createdAt || m?.time || Date.now();
    stamps.value.push(typeof ts === "number" ? ts : Date.now());
  }
}

type RenderItem =
  | { type: "sep"; label: string }
  | { type: "msg"; m: any; msgIndex: number };

const renderItems = computed<RenderItem[]>(() => {
  const out: RenderItem[] = [];
  const arr: any[] = messages.value || [];
  if (!arr.length) return out;
  ensureStamps();

  let lastDayKey = "";
  arr.forEach((m, i) => {
    const d = new Date(stamps.value[i]);
    const key = d.toDateString();
    if (key !== lastDayKey) {
      out.push({ type: "sep", label: dayLabel(d) });
      lastDayKey = key;
    }
    out.push({ type: "msg", m, msgIndex: i });
  });
  return out;
});

function itemKey(it: RenderItem, i: number) {
  return it.type === "sep" ? `sep-${i}` : `msg-${i}`;
}

function dayLabel(d: Date) {
  const today = new Date();
  const yd = new Date();
  yd.setDate(today.getDate() - 1);
  const same = (a: Date, b: Date) =>
    a.getFullYear() === b.getFullYear() &&
    a.getMonth() === b.getMonth() &&
    a.getDate() === b.getDate();

  if (same(d, today)) return "Bugün";
  if (same(d, yd)) return "Dün";
  return d.toLocaleDateString();
}

/* Gönderim */
const justSent = ref(false);
function handleSend(msg: string) {
  store.dispatch("sendMessage", msg);
  justSent.value = true;
  setTimeout(() => (justSent.value = false), 360);
}

/* Sona atla */
const messagesEl = ref<HTMLDivElement | null>(null);
const chatCardEl = ref<HTMLDivElement | null>(null);
const showJump = ref(false);

function updateJump() {
  const el = messagesEl.value;
  if (!el) return;
  const atBottom = el.scrollTop + el.clientHeight >= el.scrollHeight - 60;
  showJump.value = !atBottom;
}

async function scrollToBottom(smooth = true) {
  await nextTick();
  const el = messagesEl.value;
  if (el)
    el.scrollTo({ top: el.scrollHeight, behavior: smooth ? "smooth" : "auto" });
}

watch(
  () => messages.value?.length,
  () => {
    ensureStamps();
    scrollToBottom(true);
    showJump.value = false;
  }
);

function onScroll() {
  updateJump();
}

/* Temizle */
function clearChat() {
  try {
    store.commit("clearMessages");
  } catch {
    // eğer mutation adı farklıysa action'a düş
    store.dispatch?.("clearMessages");
  }
  stamps.value = [];
}

/* Mount */
onMounted(() => {
  store.dispatch("fetchHealth");
  scrollToBottom(false);
  messagesEl.value?.addEventListener("scroll", onScroll, { passive: true });
  updateJump();
  ensureStamps();
});

onBeforeUnmount(() => {
  messagesEl.value?.removeEventListener("scroll", onScroll as any);
});
</script>

<style scoped>
/* ===== Kök ===== */
.home-root {
  position: relative;
}

/* ===== Üst bar ===== */
.topbar {
  padding: 8px 10px;
  border-radius: 14px;
  background: var(--surface);
  border: 1px solid var(--border);
}
.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  border-radius: 999px;
  font-weight: 700;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-900);
}
.status-pill .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  box-shadow: 0 0 0 4px var(--brand-100);
}
.status-pill.ok {
  border-color: rgba(16, 185, 129, 0.25);
  background: var(--brand-50);
  color: #065f46;
}
.status-pill.ok .dot {
  background: var(--brand-600);
}
.status-pill.bad {
  border-color: rgba(239, 68, 68, 0.25);
  background: #fef2f2;
  color: #7f1d1d;
}
.status-pill.bad .dot {
  background: #ef4444;
  box-shadow: 0 0 0 4px #fee2e2;
}

.welcome {
  color: var(--text-700);
  font-size: 0.95rem;
  font-weight: 700;
}

.btn-soft {
  border: 1px solid var(--brand-200);
  background: var(--brand-50);
  color: #065f46;
  font-weight: 700;
  border-radius: 10px;
  padding: 6px 10px;
}
.btn-soft:hover {
  background: var(--brand-100);
  border-color: var(--brand-300);
}
.btn-soft.active {
  background: var(--brand-100);
  border-color: var(--brand-400);
}

/* ===== Mesaj yüzeyi ===== */
.chat-surface {
  border-radius: 20px;
  border: 1px solid var(--border);
  background: var(--surface);
  position: relative;
  overflow: hidden;
}
.glass {
  background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.06),
      rgba(255, 255, 255, 0)
    ),
    var(--surface);
  backdrop-filter: saturate(140%) blur(6px);
}
.messages {
  min-height: 50vh;
  display: flex;
  flex-direction: column;
  gap: 10px;
  scroll-behavior: smooth;
  color: var(--text-900);
  position: relative;
}

/* Gün ayırıcıları */
.day-sep {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 10px 0 6px;
}
.day-sep::before,
.day-sep::after {
  content: "";
  flex: 1 1 auto;
  height: 1px;
  background: var(--border);
}
.day-chip {
  padding: 4px 10px;
  border-radius: 999px;
  border: 1px solid var(--brand-200);
  background: var(--brand-50);
  color: #065f46;
  font-weight: 700;
  font-size: 0.9rem;
}

/* Düşünme overlay */
.thinking-overlay {
  position: sticky;
  bottom: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 10px 0 2px;
  backdrop-filter: blur(2px);
}
.thinking-text {
  color: var(--text-700);
  font-size: 0.92rem;
}
.dots {
  display: inline-flex;
  gap: 6px;
}
.dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--brand-600);
  animation: bounce 1s infinite ease-in-out;
}
.dots span:nth-child(2) {
  animation-delay: 0.12s;
}
.dots span:nth-child(3) {
  animation-delay: 0.24s;
}
@keyframes bounce {
  0%,
  80%,
  100% {
    transform: translateY(0);
    opacity: 0.7;
  }
  40% {
    transform: translateY(-5px);
    opacity: 1;
  }
}

/* Sona atla FAB */
.jump-bottom {
  position: absolute;
  right: 12px;
  bottom: 12px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid var(--brand-300);
  background: var(--brand-50);
  color: #065f46;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 22px rgba(0, 0, 0, 0.12);
  transition: transform 0.12s ease, background 0.15s ease,
    border-color 0.15s ease;
}
.jump-bottom:hover {
  transform: translateY(-1px);
  background: var(--brand-100);
  border-color: var(--brand-400);
}

/* Fade-in mesaj */
@keyframes fadeSlideIn {
  0% {
    opacity: 0;
    transform: translateY(6px) scale(0.995);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
.fade-in {
  animation: fadeSlideIn 0.24s ease-out both;
}

/* Composer */
@keyframes pulseOutline {
  0% {
    box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.25);
    border-color: var(--border);
  }
  40% {
    box-shadow: 0 0 0 6px rgba(34, 197, 94, 0.18);
    border-color: var(--brand-300);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(34, 197, 94, 0);
    border-color: var(--border);
  }
}
.sent-pulse {
  animation: pulseOutline 0.58s ease-out 1;
}

.composer-card {
  position: sticky;
  bottom: 10px;
  z-index: 5;
  border-radius: 16px;
  border: 1px solid var(--border);
  background: var(--surface);
}
.composer-surface {
  background: linear-gradient(
    180deg,
    rgba(34, 197, 94, 0.06),
    rgba(34, 197, 94, 0)
  );
  border-radius: 14px;
}

/* Input’lar */
.card-body :deep(textarea),
.card-body :deep(input[type="text"]) {
  border-radius: 12px !important;
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text-900);
}

/* Öneri chipleri */
.suggestions-wrap {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 10px 12px;
}
.suggestions {
  display: flex;
  gap: 8px;
  overflow: auto;
  scrollbar-width: thin;
}
.chip-btn {
  border: 1px solid var(--brand-200);
  background: var(--brand-50);
  color: #065f46;
  font-weight: 700;
  padding: 6px 10px;
  border-radius: 999px;
  white-space: nowrap;
}
.chip-btn:hover {
  background: var(--brand-100);
  border-color: var(--brand-300);
}

/* Mobil */
@media (max-width: 576px) {
  .messages {
    min-height: 46vh;
  }
  .chat-surface,
  .composer-card {
    border-radius: 16px;
  }
}
</style>
