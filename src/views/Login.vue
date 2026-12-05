<template>
  <!-- ✅ GECO Brand Light Theme: Paper Base / HR Asia Portal -->
  <div
    class="flex h-screen w-full overflow-hidden bg-[#F3F7F9] text-[#14263A]"
    style="height: 100dvh; font-family: 'IBM Plex Sans', sans-serif;"
  >
    <!-- ===== Left Panel: Sign In Form ===== -->
    <div
      class="login-scroll relative h-full w-full overflow-y-auto lg:w-1/2"
      style="background: linear-gradient(180deg, #fbfdfe 0%, #ffffff 320px);"
    >
      <div class="mx-auto flex min-h-full w-full max-w-[460px] flex-col justify-center px-8 py-12 sm:px-10 lg:px-12">
        <!-- Logo -->
        <div class="rise mb-10 flex items-center gap-3.5" style="animation-delay: 0ms">
          <div class="grid h-16 w-16 place-items-center rounded-2xl bg-gradient-to-br from-[#1B7FA0] to-[#0E4C63] text-white shadow-lg shadow-[#12607A]/25">
            <BriefcaseBusiness class="h-8 w-8" />
          </div>
          <div>
            <span class="block text-4xl font-bold tracking-tight text-[#14263A]">HR Asia</span>
            <span class="mt-0.5 block text-[11px] font-semibold uppercase tracking-[0.18em] text-[#5B7186]">GECO Asia · People Portal</span>
          </div>
        </div>

        <!-- Error Banner -->
        <div
          v-if="error"
          role="alert"
          class="banner-in mb-6 flex items-start gap-3 rounded-xl border border-[#C24152]/25 bg-[#FBEEF0] px-4 py-3 text-sm font-medium text-[#A93445]"
        >
          <AlertCircle class="mt-0.5 h-4 w-4 shrink-0" aria-hidden="true" />
          <p class="flex-1">{{ error }}</p>
          <button
            type="button"
            aria-label="Dismiss error"
            class="rounded-md p-0.5 transition-colors hover:text-[#7E2634] focus:outline-none focus-visible:ring-4 focus-visible:ring-[#C24152]/20"
            @click="error = ''"
          >
            <X class="h-4 w-4" />
          </button>
        </div>

        <!-- Form -->
        <form class="space-y-5" novalidate @submit.prevent="handleSubmit">
          <!-- Email -->
          <div class="rise" style="animation-delay: 120ms">
            <label for="geco-email" class="mb-2 block text-sm font-medium text-[#5B7186]">Email Address</label>
            <div class="group relative">
              <Mail
                class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-[#8CA0B3] transition-colors group-focus-within:text-[#12607A]"
                aria-hidden="true"
              />
              <input
                id="geco-email"
                ref="emailInput"
                v-model="email"
                type="email"
                required
                autocomplete="username"
                autocapitalize="none"
                spellcheck="false"
                placeholder="you@geco.asia"
                :aria-invalid="!!emailError"
                :aria-describedby="emailError ? 'geco-email-error' : undefined"
                class="h-12 w-full rounded-xl border bg-white pl-11 pr-4 text-sm text-[#14263A] transition-all placeholder:text-[#64798C] focus:outline-none focus:ring-4"
                :class="emailError
                  ? 'border-[#C24152] focus:border-[#C24152] focus:ring-[#C24152]/20'
                  : 'border-[#D9E4EC] hover:border-[#C3D2DD] focus:border-[#12607A] focus:ring-[#12607A]/20'"
                @blur="emailTouched = true"
              />
            </div>
            <p v-if="emailError" id="geco-email-error" class="mt-1.5 flex items-center gap-1.5 text-xs font-medium text-[#A93445]">
              <AlertCircle class="h-3.5 w-3.5" aria-hidden="true" />{{ emailError }}
            </p>
          </div>

          <!-- Password -->
          <div class="rise" style="animation-delay: 180ms">
            <label for="geco-password" class="mb-2 block text-sm font-medium text-[#5B7186]">Password</label>
            <div class="group relative">
              <Lock
                class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-[#8CA0B3] transition-colors group-focus-within:text-[#12607A]"
                aria-hidden="true"
              />
              <input
                id="geco-password"
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                required
                autocomplete="current-password"
                placeholder="••••••••"
                :aria-describedby="capsOn ? 'geco-caps-hint' : undefined"
                class="h-12 w-full rounded-xl border border-[#D9E4EC] bg-white pl-11 pr-12 text-sm text-[#14263A] transition-all placeholder:text-[#64798C] hover:border-[#C3D2DD] focus:border-[#12607A] focus:outline-none focus:ring-4 focus:ring-[#12607A]/20"
                @keydown="onCaps"
                @keyup="onCaps"
                @blur="capsOn = false"
              />
              <button
                type="button"
                :aria-label="showPassword ? 'Hide password' : 'Show password'"
                :aria-pressed="showPassword"
                class="absolute right-3 top-1/2 -translate-y-1/2 rounded-md p-1.5 text-[#5B7186] transition-colors hover:text-[#12607A] focus:outline-none focus-visible:ring-4 focus-visible:ring-[#12607A]/20"
                @click="showPassword = !showPassword"
              >
                <EyeOff v-if="showPassword" class="h-4 w-4" />
                <Eye v-else class="h-4 w-4" />
              </button>
            </div>
            <p v-if="capsOn" id="geco-caps-hint" class="mt-1.5 flex items-center gap-1.5 text-xs font-medium text-[#8F5E12]">
              <AlertTriangle class="h-3.5 w-3.5" aria-hidden="true" />Caps Lock is on
            </p>
          </div>

          <!-- Remember / Help -->
          <div class="rise flex items-center justify-between" style="animation-delay: 240ms">
            <label class="flex cursor-pointer select-none items-center gap-2.5 text-sm text-[#5B7186]">
              <input v-model="remember" type="checkbox" class="h-4 w-4 cursor-pointer rounded accent-[#12607A]" />
              Remember my email
            </label>
          </div>

          <!-- Submit -->
          <button
            ref="submitBtn"
            type="submit"
            :disabled="loading || success || !email || !password"
            class="rise group flex h-12 w-full items-center justify-center rounded-xl text-sm font-bold text-white transition-all focus:outline-none focus-visible:ring-4 focus-visible:ring-[#12607A]/30 disabled:cursor-not-allowed disabled:opacity-50"
            :class="success
              ? 'bg-[#177245] shadow-lg shadow-[#177245]/25'
              : 'bg-[#12607A] shadow-lg shadow-[#12607A]/25 enabled:hover:-translate-y-px enabled:hover:bg-[#0E4C63] enabled:hover:shadow-xl enabled:hover:shadow-[#12607A]/30 enabled:active:translate-y-0 enabled:active:scale-[0.99]'"
            style="animation-delay: 300ms"
          >
            <span v-if="loading" class="mr-2 h-4 w-4 animate-spin rounded-full border-2 border-white/30 border-t-white"></span>
            <Check v-else-if="success" class="mr-2 h-4 w-4" aria-hidden="true" />
            <span>{{ loading ? 'Signing in…' : success ? 'Signed in — redirecting…' : 'Sign in to Portal' }}</span>
            <ArrowRight v-if="!loading && !success" class="ml-2 h-4 w-4 transition-transform group-hover:translate-x-0.5" aria-hidden="true" />
          </button>
        </form>

        <!-- Demo Credentials -->
        <div class="rise mt-10 border-t border-[#E2EBF1] pt-6" style="animation-delay: 360ms">
          <div class="mb-4 flex flex-wrap items-center justify-between gap-2">
            <p class="flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-[#5B7186]">
              <FlaskConical class="h-3.5 w-3.5 text-[#12607A]" aria-hidden="true" />Demo Environment
            </p>
            <p class="text-[11px] text-[#64798C]">Click a profile to autofill</p>
          </div>

          <div class="space-y-3">
            <!-- HR profiles -->
            <div class="flex flex-wrap items-center gap-2">
              <span class="rounded-md bg-[#E7F2F6] px-2 py-1 text-[10px] font-bold uppercase tracking-wider text-[#0E4C63]">HR</span>
              <button
                v-for="addr in hrEmails"
                :key="addr"
                type="button"
                :aria-pressed="selectedDemo === addr"
                class="flex items-center gap-1.5 rounded-lg border px-2.5 py-1.5 text-xs font-medium transition-all focus:outline-none focus-visible:ring-4 focus-visible:ring-[#12607A]/20"
                :class="selectedDemo === addr
                  ? 'border-[#12607A] bg-[#E7F2F6] text-[#0E4C63]'
                  : 'border-[#D9E4EC] bg-white text-[#3D5166] hover:border-[#12607A]/50 hover:text-[#12607A] hover:shadow-sm'"
                @click="fillDemo(addr)"
              >
                <Check v-if="selectedDemo === addr" class="h-3 w-3" aria-hidden="true" />{{ addr }}
              </button>
            </div>

            <!-- Consultant profiles -->
            <div class="flex flex-wrap items-center gap-2">
              <span class="rounded-md bg-[#F7EEDD] px-2 py-1 text-[10px] font-bold uppercase tracking-wider text-[#8F5E12]">Consultant</span>
              <button
                v-for="addr in consultantEmails"
                :key="addr"
                type="button"
                :aria-pressed="selectedDemo === addr"
                class="flex items-center gap-1.5 rounded-lg border px-2.5 py-1.5 text-xs font-medium transition-all focus:outline-none focus-visible:ring-4 focus-visible:ring-[#12607A]/20"
                :class="selectedDemo === addr
                  ? 'border-[#12607A] bg-[#E7F2F6] text-[#0E4C63]'
                  : 'border-[#D9E4EC] bg-white text-[#3D5166] hover:border-[#12607A]/50 hover:text-[#12607A] hover:shadow-sm'"
                @click="fillDemo(addr)"
              >
                <Check v-if="selectedDemo === addr" class="h-3 w-3" aria-hidden="true" />{{ addr }}
              </button>
            </div>

            <!-- Shared password -->
            <div class="flex flex-wrap items-center gap-2 pt-1">
              <span class="text-xs font-semibold text-[#5B7186]">Password:</span>
              <code class="rounded-md border border-[#D9E4EC] bg-[#F4F8FA] px-2 py-1 font-mono text-xs text-[#14263A]">Geco@2026</code>
              <button
                type="button"
                class="flex items-center gap-1 rounded-md border px-2 py-1 text-[11px] font-semibold transition-all focus:outline-none focus-visible:ring-4 focus-visible:ring-[#12607A]/20"
                :class="copied
                  ? 'border-[#177245]/40 bg-[#EAF4EE] text-[#177245]'
                  : 'border-[#D9E4EC] bg-white text-[#5B7186] hover:border-[#12607A]/50 hover:text-[#12607A]'"
                @click="copyPassword"
              >
                <Check v-if="copied" class="h-3 w-3" aria-hidden="true" />
                <Copy v-else class="h-3 w-3" aria-hidden="true" />
                {{ copied ? 'Copied' : 'Copy' }}
              </button>
            </div>
          </div>
        </div>

        <!-- Screen-reader announcements -->
        <p class="sr-only" role="status" aria-live="polite">{{ announce }}</p>
      </div>
    </div>

    <!-- ===== Right Panel: Light Visual / Illustration ===== -->
    <div
      ref="scene"
      class="login-scroll relative hidden h-full w-1/2 overflow-y-auto border-l border-[#DCE7EE] lg:block"
      @pointermove="onSceneMove"
      @pointerleave="onSceneLeave"
    >
      <div class="relative flex min-h-full flex-col justify-center overflow-hidden">
        <!-- Base wash -->
        <div class="pointer-events-none absolute inset-0" style="background: linear-gradient(155deg, #f4fafb 0%, #e7f1f5 45%, #edf6f0 100%);"></div>

        <!-- Brand glow effects (parallax depth) -->
        <div
          class="pointer-events-none absolute -right-24 -top-24 h-[420px] w-[420px] rounded-full bg-[rgba(18,96,122,0.16)] blur-[100px] transition-transform duration-700 ease-out"
          :style="drift(-22)"
        ></div>
        <div
          class="pointer-events-none absolute -bottom-20 -left-20 h-80 w-80 rounded-full bg-[rgba(23,114,69,0.14)] blur-[90px] transition-transform duration-700 ease-out"
          :style="drift(-16)"
        ></div>
        <div
          class="pointer-events-none absolute left-8 top-1/3 h-56 w-56 rounded-full bg-[rgba(176,118,26,0.12)] blur-[80px] transition-transform duration-700 ease-out"
          :style="drift(-12)"
        ></div>

        <!-- Dot grid -->
        <div
          class="pointer-events-none absolute inset-0 opacity-10 transition-transform duration-700 ease-out"
          :style="[drift(-6), { backgroundImage: 'radial-gradient(#12607A 1px, transparent 1px)', backgroundSize: '28px 28px' }]"
        ></div>

        <!-- Composition -->
        <div class="rise relative z-10 mx-auto w-full max-w-lg px-12 py-16" style="animation-delay: 200ms">
          <div
            class="relative mx-auto aspect-square w-full max-w-md transition-transform duration-700 ease-out"
            :style="drift(12)"
          >
            <!-- Pedestal -->
            <div class="absolute bottom-0 left-1/2 h-32 w-[120%] -translate-x-1/2 rounded-[50%] border border-[#D9E4EC] bg-white/70 shadow-[0_30px_60px_-25px_rgba(18,32,51,0.35)]"></div>

            <!-- Floating Card 1: Payroll (Amber) -->
            <div class="animate-float-slow absolute left-0 top-6 w-44 -rotate-6 rounded-2xl border border-[#DCE7EE] bg-white p-4 shadow-xl shadow-[#122033]/10">
              <div class="flex items-center gap-2">
                <span class="grid h-7 w-7 place-items-center rounded-lg bg-[#F7EEDD]">
                  <Wallet class="h-3.5 w-3.5 text-[#8F5E12]" aria-hidden="true" />
                </span>
                <span class="text-[10px] font-bold uppercase tracking-wider text-[#8F5E12]">&nbsp;</span>
              </div>
              <p class="mt-2 text-lg font-bold text-[#14263A]">&nbsp;</p>
              <p class="mt-0.5 text-[10px] font-medium text-[#64798C]">&nbsp;</p>
            </div>

            <!-- Floating Card 2: Leave (Success) -->
            <div class="animate-float-delayed absolute right-0 top-16 w-40 rotate-12 rounded-2xl border border-[#DCE7EE] bg-white p-3.5 shadow-xl shadow-[#122033]/10">
              <span class="grid h-8 w-8 place-items-center rounded-full bg-[#177245]/10">
                <Check class="h-4 w-4 text-[#177245]" aria-hidden="true" />
              </span>
              <p class="mt-2 text-xs font-semibold text-[#14263A]">Leave approved</p>
              <p class="mt-0.5 text-[10px] font-medium text-[#64798C]">Mika S. · Dec 8–12</p>
            </div>

            <!-- Central Screen -->
            <div class="absolute inset-0 z-10 flex items-center justify-center">
              <div class="animate-float-screen flex h-72 w-80 flex-col justify-between rounded-3xl border border-[#DCE7EE] bg-white p-5 shadow-2xl shadow-[#122033]/15">
                <!-- Window controls -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1.5">
                    <span class="h-2.5 w-2.5 rounded-full bg-[#C24152]/70"></span>
                    <span class="h-2.5 w-2.5 rounded-full bg-[#B0761A]/70"></span>
                    <span class="h-2.5 w-2.5 rounded-full bg-[#177245]/70"></span>
                  </div>
                  <span class="text-[10px] font-medium text-[#8CA0B3]">&nbsp;</span>
                </div>

                <!-- Greeting -->
                <div>
                  <p class="text-sm font-bold text-[#14263A]">Welcome to HR Asia</p>
                  <p class="text-[10px] text-[#64798C]">Today · Sat, Dec 5 2026</p>
                </div>

                <!-- Stats -->
                <div class="grid grid-cols-2 gap-2">
                  <div class="rounded-lg bg-[#F4F8FA] px-3 py-2">
                    <p class="text-base font-bold text-[#14263A]">&nbsp;</p>
                    <p class="text-[10px] font-medium text-[#64798C]">&nbsp;</p>
                  </div>
                  <div class="rounded-lg bg-[#F4F8FA] px-3 py-2">
                    <p class="text-base font-bold text-[#177245]">&nbsp;</p>
                    <p class="text-[10px] font-medium text-[#64798C]">&nbsp;</p>
                  </div>
                </div>

                <!-- Teal highlight: Onboarding -->
                <div class="flex items-center gap-3 rounded-xl border border-[#12607A]/25 bg-gradient-to-br from-[#12607A]/10 to-[#12607A]/5 p-3">
                  <div class="grid h-9 w-9 shrink-0 place-items-center rounded-lg bg-[#12607A] shadow-lg shadow-[#12607A]/40">
                    <BriefcaseBusiness class="h-4 w-4 text-white" aria-hidden="true" />
                  </div>
                  <div class="min-w-0 flex-1">
                    <div class="flex items-center justify-between">
                      <p class="text-xs font-semibold text-[#14263A]">&nbsp;</p>
                      <p class="text-[10px] font-bold text-[#0E4C63]">&nbsp;</p>
                    </div>
                    <div class="mt-1.5 h-1.5 w-full overflow-hidden rounded-full bg-white">
                      <div class="h-full w-[72%] rounded-full bg-gradient-to-r from-[#12607A] to-[#1B7FA0]"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import {
  AlertCircle, AlertTriangle, ArrowRight, BriefcaseBusiness, Check, Copy,
  Eye, EyeOff, FlaskConical, Lock, Mail, UserPlus, Wallet, X,
} from 'lucide-vue-next'

const router = useRouter()
const auth = useAuthStore()

const DEMO_PASSWORD = 'Geco@2026'
const REMEMBER_KEY = 'geco.hr.rememberedEmail'
const hrEmails = ['tricia.almodiente@geco.asia', 'mika.santos@geco.asia', 'ramon.cruz@geco.asia'] as const
const consultantEmails = ['kyay.mon@geco.asia', 'daniel.ong@geco.asia', 'angela.reyes@geco.asia'] as const

const email = ref('')
const password = ref('')
const showPassword = ref(false)
const loading = ref(false)
const success = ref(false)
const error = ref('')
const remember = ref(false)
const emailTouched = ref(false)
const capsOn = ref(false)
const selectedDemo = ref('')
const copied = ref(false)
const announce = ref('')

const emailInput = ref<HTMLInputElement | null>(null)
const submitBtn = ref<HTMLButtonElement | null>(null)
const scene = ref<HTMLElement | null>(null)
const par = ref({ x: 0, y: 0 })
const reduceMotion = typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches

let copyTimer: number | undefined
let redirectTimer: number | undefined

const emailValid = computed(() => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value.trim()))
const emailError = computed(() => {
  if (!emailTouched.value) return ''
  if (!email.value.trim()) return 'Email is required.'
  if (!emailValid.value) return 'Enter a valid email address.'
  return ''
})

onMounted(() => {
  try {
    const saved = localStorage.getItem(REMEMBER_KEY)
    if (saved) {
      email.value = saved
      remember.value = true
    }
  } catch { /* storage unavailable */ }
})

watch(email, (v) => {
  if (v !== selectedDemo.value) selectedDemo.value = ''
})

function onCaps(e: KeyboardEvent) {
  capsOn.value = e.getModifierState?.('CapsLock') ?? false
}

async function fillDemo(addr: string) {
  email.value = addr
  password.value = DEMO_PASSWORD
  selectedDemo.value = addr
  emailTouched.value = false
  error.value = ''
  announce.value = `Demo credentials filled for ${addr}. Press Sign in to continue.`
  await nextTick()
  submitBtn.value?.focus()
}

async function copyPassword() {
  try {
    await navigator.clipboard.writeText(DEMO_PASSWORD)
  } catch {
    const ta = document.createElement('textarea')
    ta.value = DEMO_PASSWORD
    ta.style.position = 'fixed'
    ta.style.opacity = '0'
    document.body.appendChild(ta)
    ta.select()
    try { document.execCommand('copy') } catch { /* noop */ } finally { document.body.removeChild(ta) }
  }
  copied.value = true
  announce.value = 'Demo password copied to clipboard.'
  window.clearTimeout(copyTimer)
  copyTimer = window.setTimeout(() => { copied.value = false }, 1600)
}

async function handleSubmit() {
  if (loading.value || success.value) return

  error.value = ''
  emailTouched.value = true
  if (!emailValid.value) {
    emailInput.value?.focus()
    return
  }

  loading.value = true
  try {
    await auth.signIn(email.value.trim(), password.value)
    try {
      remember.value
        ? localStorage.setItem(REMEMBER_KEY, email.value.trim())
        : localStorage.removeItem(REMEMBER_KEY)
    } catch { /* storage unavailable */ }
    success.value = true
    announce.value = 'Signed in. Redirecting…'
    redirectTimer = window.setTimeout(() => {
      router.push(auth.role === 'consultant' ? '/portal' : '/dashboard')
    }, 650)
  } catch (err: any) {
    const msg = err?.message || ''
    error.value = msg.includes('Invalid login credentials')
      ? 'Invalid email or password. Please try again.'
      : msg || 'Sign-in failed. Please try again.'
  } finally {
    loading.value = false
  }
}

/* Pointer parallax for the right-hand scene */
function drift(mult: number) {
  return {
    transform: `translate3d(${(par.value.x * mult).toFixed(1)}px, ${(par.value.y * mult).toFixed(1)}px, 0)`,
  }
}
function onSceneMove(e: PointerEvent) {
  if (reduceMotion || e.pointerType !== 'mouse' || !scene.value) return
  const r = scene.value.getBoundingClientRect()
  par.value = { x: (e.clientX - r.left) / r.width - 0.5, y: (e.clientY - r.top) / r.height - 0.5 }
}
function onSceneLeave() {
  par.value = { x: 0, y: 0 }
}

onBeforeUnmount(() => {
  window.clearTimeout(copyTimer)
  window.clearTimeout(redirectTimer)
})
</script>

<style>
/* IBM Plex Sans */
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap');
</style>

<style scoped>
/* ===== Brand-language scrollbars ===== */
.login-scroll {
  scrollbar-width: thin;
  scrollbar-color: #b9cbd8 #eef4f7;
}
.login-scroll::-webkit-scrollbar { width: 10px; }
.login-scroll::-webkit-scrollbar-track { background: #eef4f7; }
.login-scroll::-webkit-scrollbar-thumb {
  background: #c3d2dd;
  border-radius: 8px;
  border: 2px solid #eef4f7;
}
.login-scroll::-webkit-scrollbar-thumb:hover { background: #12607a; }

/* ===== Entrance motion (backwards fill so hover transforms stay live) ===== */
@keyframes rise {
  from { opacity: 0; transform: translateY(14px); }
  to { opacity: 1; transform: translateY(0); }
}
.rise { animation: rise 0.7s cubic-bezier(0.22, 1, 0.36, 1) backwards; }

@keyframes bannerIn {
  from { opacity: 0; transform: translateY(-6px); }
  to { opacity: 1; transform: translateY(0); }
}
.banner-in { animation: bannerIn 0.3s ease-out backwards; }

/* ===== Floating scene ===== */
@keyframes float-slow {
  0%, 100% { transform: translateY(0) rotate(-6deg); }
  50% { transform: translateY(-14px) rotate(-6deg); }
}
@keyframes float-delayed {
  0%, 100% { transform: translateY(0) rotate(12deg); }
  50% { transform: translateY(-10px) rotate(12deg); }
}
@keyframes float-third {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}
@keyframes float-screen {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-7px); }
}
.animate-float-slow { animation: float-slow 6s ease-in-out infinite; }
.animate-float-delayed { animation: float-delayed 5s ease-in-out infinite 1s; }
.animate-float-third { animation: float-third 7s ease-in-out infinite 0.5s; }
.animate-float-screen { animation: float-screen 9s ease-in-out infinite; }

/* ===== Reduced motion ===== */
@media (prefers-reduced-motion: reduce) {
  .rise,
  .banner-in,
  .animate-float-slow,
  .animate-float-delayed,
  .animate-float-third,
  .animate-float-screen {
    animation: none !important;
  }
}
</style>