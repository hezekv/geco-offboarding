<template>
<article class="prose prose-slate max-w-none">

  <!-- ═══════════════════════ INTRODUCTION ═══════════════════════ -->
  <section id="introduction" class="mb-20 scroll-mt-8">
    <div class="mb-6 flex items-center gap-3">
      <div class="h-8 w-1 rounded-full bg-[#12607A]"></div>
      <h1 class="text-4xl font-bold tracking-tight text-[#122033]">GECO Asia Design System</h1>
    </div>
    <p class="text-lg leading-relaxed text-[#64758b]">
      Welcome to the official design system for the GECO Asia HR Business Partner Portal. This comprehensive guide documents the visual language, component library, and interaction patterns used to build a cohesive, accessible, and professional workforce management platform for Southeast Asia operations.
    </p>
    <div class="mt-8 grid gap-4 md:grid-cols-3">
      <div class="rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
        <div class="mb-2 text-2xl font-bold text-[#12607A]">v1.0</div>
        <p class="text-sm text-[#475569]">Production-ready component library</p>
      </div>
      <div class="rounded-xl border border-[#177245]/20 bg-[#177245]/5 p-5">
        <div class="mb-2 text-2xl font-bold text-[#177245]">WCAG 2.1</div>
        <p class="text-sm text-[#475569]">AA compliance throughout</p>
      </div>
      <div class="rounded-xl border border-[#B0761A]/20 bg-[#B0761A]/5 p-5">
        <div class="mb-2 text-2xl font-bold text-[#B0761A]">IBM Plex Sans</div>
        <p class="text-sm text-[#475569]">Primary typeface family</p>
      </div>
    </div>
    <div class="mt-8 rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-6">
      <h3 class="mb-3 text-base font-bold text-[#122033]">Quick Links</h3>
      <div class="grid gap-2 text-sm">
        <a href="#colors" class="text-[#12607A] hover:underline">→ Color System & Status Palette</a>
        <a href="#buttons" class="text-[#12607A] hover:underline">→ Button Components</a>
        <a href="#badges" class="text-[#12607A] hover:underline">→ Status Pills & Badges</a>
        <a href="#accessibility" class="text-[#12607A] hover:underline">→ Accessibility Guidelines</a>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ COLORS ═══════════════════════ -->
  <section id="colors" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Color System</h2>
    <p class="mb-8 text-[#64758b]">Our palette is anchored by deep corporate navy and vibrant teal, supplemented by semantic status colors for clear visual communication.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Brand Colors</h3>
    <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
      <div v-for="color in brandColors" :key="color.name" class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white shadow-sm">
        <div class="h-32" :style="{ backgroundColor: color.hex }"></div>
        <div class="p-4">
          <p class="text-sm font-bold text-[#122033]">{{ color.name }}</p>
          <p class="mt-1 font-mono text-xs text-[#8A9BB0]">{{ color.hex }}</p>
          <p class="mt-2 text-xs text-[#64758b]">{{ color.usage }}</p>
        </div>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Semantic Status Colors</h3>
    <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
      <div v-for="color in statusColors" :key="color.name" class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white shadow-sm">
        <div class="h-32" :style="{ backgroundColor: color.hex }"></div>
        <div class="p-4">
          <p class="text-sm font-bold text-[#122033]">{{ color.name }}</p>
          <p class="mt-1 font-mono text-xs text-[#8A9BB0]">{{ color.hex }}</p>
          <p class="mt-2 text-xs text-[#64758b]">{{ color.usage }}</p>
        </div>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Opacity Tints</h3>
    <p class="mb-4 text-sm text-[#64758b]">We use opacity modifiers for subtle backgrounds and icon containers.</p>
    <div class="grid gap-3 md:grid-cols-6">
      <div v-for="opacity in opacities" :key="opacity.label" class="text-center">
        <div class="mx-auto h-16 w-16 rounded-xl border border-[#e2e8f0]" :style="{ backgroundColor: `rgba(18, 96, 122, ${Number(opacity.value) / 100})` }"></div>
        <p class="mt-2 font-mono text-xs text-[#8A9BB0]">{{ opacity.label }}</p>
      </div>
    </div>

    <div class="mt-8 rounded-xl border border-[#C24152]/20 bg-[#C24152]/5 p-5">
      <p class="text-sm text-[#C24152]"><strong>⚠️ Important:</strong> Never use pure black (<code class="rounded bg-white px-1.5 py-0.5 text-xs">#000</code>) for text. Use <code class="rounded bg-white px-1.5 py-0.5 text-xs">#122033</code> (navy) or <code class="rounded bg-white px-1.5 py-0.5 text-xs">#16202e</code> (ink) for headings and body text to keep contrast comfortable and on-brand.</p>
    </div>
  </section>

  <!-- ═══════════════════════ TYPOGRAPHY ═══════════════════════ -->
  <section id="typography" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Typography</h2>
    <p class="mb-8 text-[#64758b]">IBM Plex Sans provides excellent legibility at small sizes while maintaining a modern, geometric feel at display sizes.</p>
    <div class="mb-6 rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-6">
      <h3 class="mb-2 text-sm font-bold text-[#122033]">Font Stack</h3>
      <code class="text-xs text-[#475569]">'IBM Plex Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif</code>
    </div>
    <div class="space-y-6">
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-4xl font-bold text-[#122033]">Heading 1</span>
        <code class="text-xs text-[#8A9BB0]">text-4xl font-bold</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-3xl font-bold text-[#122033]">Heading 2</span>
        <code class="text-xs text-[#8A9BB0]">text-3xl font-bold</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-2xl font-bold text-[#122033]">Heading 3</span>
        <code class="text-xs text-[#8A9BB0]">text-2xl font-bold</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-xl font-bold text-[#122033]">Heading 4</span>
        <code class="text-xs text-[#8A9BB0]">text-xl font-bold</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-lg font-semibold text-[#122033]">Heading 5</span>
        <code class="text-xs text-[#8A9BB0]">text-lg font-semibold</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-base text-[#475569]">Body Text (Base)</span>
        <code class="text-xs text-[#8A9BB0]">text-base text-[#475569]</code>
      </div>
      <div class="flex items-baseline justify-between border-b border-dashed border-[#e2e8f0] pb-4">
        <span class="text-sm text-[#64758b]">Small / Metadata</span>
        <code class="text-xs text-[#8A9BB0]">text-sm text-[#64758b]</code>
      </div>
      <div class="flex items-baseline justify-between">
        <span class="text-xs text-[#8A9BB0]">Tiny / Labels</span>
        <code class="text-xs text-[#8A9BB0]">text-xs text-[#8A9BB0]</code>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ SPACING & SHAPE ═══════════════════════ -->
  <section id="spacing" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Spacing & Shape</h2>
    <p class="mb-8 text-[#64758b]">We use a 4px base grid system via Tailwind's spacing scale. Border radii are standardized for consistency.</p>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Spacing Scale</h3>
    <div class="space-y-3">
      <div v-for="space in spacingScale" :key="space.label" class="flex items-center gap-4">
        <div class="w-32 text-right font-mono text-xs text-[#8A9BB0]">{{ space.label }}</div>
        <div class="h-8 rounded bg-[#12607A]/20" :style="{ width: space.width }"></div>
        <div class="text-xs text-[#475569]">{{ space.value }}</div>
      </div>
    </div>
    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Border Radius</h3>
    <div class="grid gap-6 md:grid-cols-4">
      <div class="text-center">
        <div class="mx-auto h-20 w-20 rounded-[10px] border-2 border-[#12607A] bg-[#12607A]/10"></div>
        <p class="mt-3 text-sm font-bold text-[#122033]">Standard</p>
        <code class="text-xs text-[#8A9BB0]">rounded-[10px]</code>
        <p class="mt-1 text-xs text-[#64758b]">Buttons, inputs</p>
      </div>
      <div class="text-center">
        <div class="mx-auto h-20 w-20 rounded-xl border-2 border-[#12607A] bg-[#12607A]/10"></div>
        <p class="mt-3 text-sm font-bold text-[#122033]">Medium</p>
        <code class="text-xs text-[#8A9BB0]">rounded-xl</code>
        <p class="mt-1 text-xs text-[#64758b]">Cards, modals</p>
      </div>
      <div class="text-center">
        <div class="mx-auto h-20 w-20 rounded-2xl border-2 border-[#12607A] bg-[#12607A]/10"></div>
        <p class="mt-3 text-sm font-bold text-[#122033]">Large</p>
        <code class="text-xs text-[#8A9BB0]">rounded-2xl</code>
        <p class="mt-1 text-xs text-[#64758b]">Hero cards, tables</p>
      </div>
      <div class="text-center">
        <div class="mx-auto h-20 w-20 rounded-full border-2 border-[#12607A] bg-[#12607A]/10"></div>
        <p class="mt-3 text-sm font-bold text-[#122033]">Full</p>
        <code class="text-xs text-[#8A9BB0]">rounded-full</code>
        <p class="mt-1 text-xs text-[#64758b]">Avatars, pills</p>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ ICONOGRAPHY ═══════════════════════ -->
  <section id="iconography" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Iconography</h2>
    <p class="mb-8 text-[#64758b]">We use Lucide icons for their clean, consistent stroke weight and excellent accessibility.</p>
    <div class="mb-6 rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-6">
      <h3 class="mb-2 text-sm font-bold text-[#122033]">Icon Library</h3>
      <code class="text-xs text-[#475569]">lucide-vue-next</code>
    </div>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Size Conventions</h3>
    <div class="space-y-4">
      <div class="flex items-center gap-4 rounded-lg border border-[#e2e8f0] bg-white p-4">
        <User class="h-4 w-4 text-[#122033]" />
        <div class="flex-1">
          <p class="text-sm font-semibold text-[#122033]">16px (h-4 w-4)</p>
          <p class="text-xs text-[#64758b]">Inline text, badges, small buttons</p>
        </div>
        <code class="text-xs text-[#8A9BB0]">h-4 w-4</code>
      </div>
      <div class="flex items-center gap-4 rounded-lg border border-[#e2e8f0] bg-white p-4">
        <User class="h-5 w-5 text-[#122033]" />
        <div class="flex-1">
          <p class="text-sm font-semibold text-[#122033]">20px (h-5 w-5)</p>
          <p class="text-xs text-[#64758b]">Navigation, standard buttons</p>
        </div>
        <code class="text-xs text-[#8A9BB0]">h-5 w-5</code>
      </div>
      <div class="flex items-center gap-4 rounded-lg border border-[#e2e8f0] bg-white p-4">
        <User class="h-6 w-6 text-[#122033]" />
        <div class="flex-1">
          <p class="text-sm font-semibold text-[#122033]">24px (h-6 w-6)</p>
          <p class="text-xs text-[#64758b]">Large buttons, hero sections</p>
        </div>
        <code class="text-xs text-[#8A9BB0]">h-6 w-6</code>
      </div>
    </div>
    <div class="mt-8 rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
      <p class="text-sm text-[#12607A]"><strong>✓ Best Practice:</strong> Always add <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-label</code> to icon-only buttons for screen readers.</p>
    </div>
  </section>

  <!-- ═══════════════════════ ELEVATION & MOTION ═══════════════════════ -->
  <section id="elevation" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Elevation & Motion</h2>
    <p class="mb-8 text-[#64758b]">Shadows and transitions create depth and provide feedback for user interactions.</p>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Shadow Scale</h3>
    <div class="grid gap-6 md:grid-cols-3">
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-6 shadow-sm">
        <p class="text-sm font-bold text-[#122033]">Shadow Small</p>
        <p class="mt-1 text-xs text-[#64758b]">Subtle elevation for cards</p>
        <code class="mt-3 block text-xs text-[#8A9BB0]">shadow-sm</code>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-6 shadow-md">
        <p class="text-sm font-bold text-[#122033]">Shadow Medium</p>
        <p class="mt-1 text-xs text-[#64758b]">Hover states, dropdowns</p>
        <code class="mt-3 block text-xs text-[#8A9BB0]">shadow-md</code>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-6 shadow-lg">
        <p class="text-sm font-bold text-[#122033]">Shadow Large</p>
        <p class="mt-1 text-xs text-[#64758b]">Modals, floating elements</p>
        <code class="mt-3 block text-xs text-[#8A9BB0]">shadow-lg</code>
      </div>
    </div>
    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Transitions</h3>
    <div class="space-y-3">
      <div class="rounded-lg border border-[#e2e8f0] bg-white p-4">
        <p class="text-sm font-semibold text-[#122033]">150ms ease-in-out</p>
        <p class="text-xs text-[#64758b]">Standard transition for hover states</p>
        <code class="mt-2 block text-xs text-[#8A9BB0]">transition-all duration-150</code>
      </div>
      <div class="rounded-lg border border-[#e2e8f0] bg-white p-4">
        <p class="text-sm font-semibold text-[#122033]">200ms ease-in-out</p>
        <p class="text-xs text-[#64758b]">Dropdown animations, expand/collapse</p>
        <code class="mt-2 block text-xs text-[#8A9BB0]">transition-all duration-200</code>
      </div>
    </div>
    <div class="mt-8 rounded-xl border border-[#B0761A]/20 bg-[#B0761A]/5 p-5">
      <p class="text-sm text-[#B0761A]"><strong>⚠️ Accessibility:</strong> Always respect <code class="rounded bg-white px-1.5 py-0.5 text-xs">prefers-reduced-motion</code> media query for users with motion sensitivities.</p>
    </div>
  </section>

  <!-- ═══════════════════════ BUTTONS ═══════════════════════ -->
  <section id="buttons" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Buttons</h2>
    <p class="mb-8 text-[#64758b]">Buttons trigger actions. Use primary buttons for main actions, secondary for alternatives, and ghost for less important actions.</p>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Button Variants</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-4">
        <button class="inline-flex h-10 items-center gap-2 rounded-[10px] bg-[#12607A] px-5 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-[#0E4C63]">
          <Check class="h-4 w-4" /> Primary Action
        </button>
        <button class="inline-flex h-10 items-center gap-2 rounded-[10px] border border-[#d5dee8] bg-white px-5 text-sm font-semibold text-[#122033] transition-colors hover:bg-[#f2f6fa]">
          <User class="h-4 w-4" /> Secondary
        </button>
        <button class="inline-flex h-10 items-center gap-2 rounded-[10px] border border-[#C24152] bg-[#C24152] px-5 text-sm font-semibold text-white transition-colors hover:bg-[#a03542]">
          <X class="h-4 w-4" /> Destructive
        </button>
        <button class="inline-flex h-10 items-center gap-2 rounded-[10px] px-5 text-sm font-semibold text-[#12607A] transition-colors hover:bg-[#12607A]/5">
          <ArrowRight class="h-4 w-4" /> Ghost Link
        </button>
      </div>
    </div>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Button Sizes</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-4">
        <button class="inline-flex h-9 items-center gap-2 rounded-[10px] bg-[#12607A] px-4 text-xs font-semibold text-white">Small</button>
        <button class="inline-flex h-10 items-center gap-2 rounded-[10px] bg-[#12607A] px-5 text-sm font-semibold text-white">Default</button>
        <button class="inline-flex h-12 items-center gap-2 rounded-[10px] bg-[#12607A] px-7 text-base font-bold text-white">Large</button>
      </div>
    </div>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Icon-Only Buttons</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-4">
        <button aria-label="Edit" class="grid h-10 w-10 place-items-center rounded-[10px] border border-[#d5dee8] bg-white text-[#64758b] transition-colors hover:bg-[#f2f6fa]">
          <Edit class="h-4 w-4" />
        </button>
        <button aria-label="Delete" class="grid h-10 w-10 place-items-center rounded-[10px] border border-[#d5dee8] bg-white text-[#C24152] transition-colors hover:bg-[#C24152]/5">
          <Trash2 class="h-4 w-4" />
        </button>
        <button aria-label="Download" class="grid h-10 w-10 place-items-center rounded-[10px] border border-[#d5dee8] bg-white text-[#12607A] transition-colors hover:bg-[#12607A]/5">
          <Download class="h-4 w-4" />
        </button>
      </div>
    </div>
    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Do's and Don'ts</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-xl border border-[#177245]/20 bg-[#177245]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#177245]">✓ Do</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• Use clear, action-oriented labels</li>
          <li>• Limit to one primary button per section</li>
          <li>• Add loading spinners for async actions</li>
          <li>• Provide focus states for keyboard users</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#C24152]/20 bg-[#C24152]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#C24152]">✗ Don't</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• Use vague labels like "Click here"</li>
          <li>• Place two primary buttons side-by-side</li>
          <li>• Disable buttons without explanation</li>
          <li>• Use buttons for navigation (use links)</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ FORMS & INPUTS ═══════════════════════ -->
  <section id="inputs" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Forms & Inputs</h2>
    <p class="mb-8 text-[#64758b]">All form controls share the house field style: 44px height, 10px radius, <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">#d5dee8</code> border, and a 3px teal focus ring. Labels sit above the field in extra-small medium weight.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Text Fields</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="grid gap-6 md:grid-cols-2">
        <label class="block">
          <span :class="labelCls">Full name</span>
          <input type="text" :class="inputCls" placeholder="e.g. Priya Nair" />
          <span class="mt-1.5 block text-[11.5px] text-[#8A9BB0]">Default state with placeholder</span>
        </label>
        <label class="block">
          <span :class="labelCls">Email (live validation)</span>
          <div class="relative">
            <Mail class="pointer-events-none absolute left-[14px] top-1/2 h-4 w-4 -translate-y-1/2 text-[#8a97a8]" aria-hidden="true" />
            <input
              v-model="emailDemo"
              type="email"
              :class="[inputCls, 'pl-10', emailDemoError ? 'border-[#C24152] focus:border-[#C24152] focus:ring-[rgba(194,65,82,.18)]' : '']"
              placeholder="name@geco.asia"
              :aria-invalid="!!emailDemoError"
              @blur="emailDemoTouched = true"
            />
          </div>
          <span v-if="emailDemoError" class="mt-1.5 flex items-center gap-1.5 text-[12.5px] font-medium text-[#C24152]">
            <AlertCircle class="h-3.5 w-3.5" aria-hidden="true" />{{ emailDemoError }}
          </span>
          <span v-else class="mt-1.5 block text-[11.5px] text-[#8A97a8]">Type an invalid address, then blur the field</span>
        </label>
        <label class="block">
          <span :class="labelCls">Asset tag (disabled)</span>
          <input type="text" value="GECO-LT-1042" disabled :class="inputCls + ' cursor-not-allowed bg-[#f8fafc] text-[#8A9BB0]'" />
          <span class="mt-1.5 block text-[11.5px] text-[#8A9BB0]">Auto-generated values are read-only</span>
        </label>
        <label class="block">
          <span :class="labelCls">Engagement start</span>
          <input type="date" :class="inputCls" />
          <span class="mt-1.5 block text-[11.5px] text-[#8A9BB0]">Native date picker, ISO value</span>
        </label>
        <label class="block">
          <span :class="labelCls">Status (select)</span>
          <select :class="inputCls">
            <option value="prospect">Prospect</option>
            <option value="active">Active</option>
            <option value="on_bench">On Bench</option>
          </select>
        </label>
        <label class="block">
          <span :class="labelCls">Notes (textarea)</span>
          <textarea rows="3" :class="inputCls + ' h-auto resize-y py-[11px] leading-[1.5]'" placeholder="Additional context…"></textarea>
        </label>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Search Field</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="relative max-w-md">
        <Search class="pointer-events-none absolute left-[14px] top-1/2 h-4 w-4 -translate-y-1/2 text-[#8a97a8]" aria-hidden="true" />
        <input
          v-model="searchDemo"
          type="text"
          placeholder="Search consultants..."
          class="h-[46px] w-full rounded-[10px] border border-[#d5dee8] bg-white pl-[42px] pr-9 text-sm text-[#16202e] transition-[border-color,box-shadow] duration-150 placeholder:text-[#8a97a8] hover:border-[#b9c8d8] focus:border-[#122033] focus:outline-none focus:ring-[3px] focus:ring-[rgba(14,116,144,.25)]"
        />
        <button
          v-if="searchDemo"
          type="button"
          aria-label="Clear search"
          class="absolute right-2 top-1/2 grid h-6 w-6 -translate-y-1/2 place-items-center rounded-full text-[#8a97a8] transition-colors hover:bg-[#e9eef5] hover:text-[#16202e]"
          @click="searchDemo = ''"
        >
          <X class="h-3 w-3" />
        </button>
      </div>
      <p class="mt-3 text-xs text-[#64758b]">46px tall, tinted <code class="rounded bg-white px-1.5 py-0.5 text-xs">bg-[#f8fafc]</code> at rest, white on focus. Clear button appears only when the field has a value.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Combobox (type-ahead filter)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="relative max-w-md" @click.stop>
        <span :class="labelCls">Consultant filter</span>
        <input
          type="text"
          role="combobox"
          aria-autocomplete="list"
          :aria-expanded="comboOpen"
          :value="comboText"
          placeholder="All consultants (full catalog)"
          :class="inputCls + ' pr-10'"
          @focus="comboEditing = true; comboOpen = true"
          @input="onComboInput"
          @blur="closeCombo"
          @keydown.esc.prevent="comboText = comboSelectedLabel; comboEditing = false; comboOpen = false"
        />
        <button
          type="button"
          tabindex="-1"
          aria-label="Toggle consultant options"
          class="absolute right-3 top-[38px] text-[#8a97a8] transition-colors hover:text-[#16202e]"
          @mousedown.prevent
          @click="comboOpen ? closeCombo() : (comboEditing = false, comboText = comboSelectedLabel, comboOpen = true)"
        >
          <ChevronDown class="h-4 w-4 transition-transform duration-200" :class="comboOpen ? 'rotate-180' : ''" />
        </button>
        <div v-show="comboOpen" role="listbox" class="absolute left-0 right-0 top-full z-30 mt-1 max-h-72 overflow-y-auto rounded-[10px] border border-[#d5dee8] bg-white p-1 shadow-xl">
          <div
            v-for="opt in filteredComboOptions"
            :key="opt.id"
            role="option"
            tabindex="0"
            :aria-selected="comboSelected === opt.id"
            class="cursor-pointer rounded-lg px-4 py-2.5 text-sm transition-colors hover:bg-[#f2f6fa] focus:bg-[#e9eef5] focus:outline-none"
            @mousedown.prevent
            @click="selectCombo(opt)"
            @keydown.enter.prevent="selectCombo(opt)"
          >
            <div class="flex items-center justify-between gap-2">
              <span :class="comboSelected === opt.id ? 'font-semibold text-[#16202e]' : 'text-[#475569]'">{{ opt.name }}</span>
              <Check v-if="comboSelected === opt.id" class="h-4 w-4 flex-shrink-0 text-[#12607A]" />
            </div>
          </div>
          <div v-if="!filteredComboOptions.length" class="px-4 py-3 text-[13px] text-[#8A9BB0]">No matching consultants.</div>
        </div>
      </div>
      <p class="mt-3 text-xs text-[#64758b]">House pattern from Assets & Access and Time & Leave: focus opens the list, typing filters, Enter/click selects, Esc or blur restores the last valid selection. Invalid free text is always discarded.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Checkbox & Toggle Switch</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-10">
        <label class="flex cursor-pointer select-none items-center gap-2.5 text-sm text-[#475569]">
          <input v-model="checkboxDemo" type="checkbox" class="h-4 w-4 cursor-pointer rounded accent-[#12607A]" />
          Remember my email
        </label>
        <div class="flex items-center gap-3">
          <button
            type="button"
            role="switch"
            :aria-checked="switchDemo"
            aria-label="Requirement status toggle"
            class="relative inline-block h-3 w-5 flex-shrink-0 cursor-pointer rounded-full transition-colors duration-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#198754] focus-visible:ring-offset-2"
            :class="switchDemo ? 'bg-[#198754]' : 'bg-[#e2e8f0]'"
            @click="switchDemo = !switchDemo"
          >
            <span
              class="absolute left-0 top-0 h-3 w-3 rounded-full border bg-white shadow-sm transition-transform duration-300"
              :class="switchDemo ? 'translate-x-2 border-[#198754]' : 'translate-x-0 border-[#cbd5e1]'"
            ></span>
          </button>
          <span class="text-sm font-medium text-[#16202e]">{{ switchDemo ? 'Active' : 'Inactive' }}</span>
          <code class="text-xs text-[#8A9BB0]">role="switch" · h-3 w-5</code>
        </div>
      </div>
      <p class="mt-4 text-xs text-[#64758b]">The compact 12px switch is used inline in configuration table rows, paired with a hover tooltip ("Click to make inactive/active"). Updates are optimistic — the UI flips immediately, then persists.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">File Upload</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div
        class="grid max-w-md cursor-pointer justify-items-center gap-2.5 rounded-xl border-[1.5px] border-dashed border-[#c6d3e0] bg-white px-4 py-[26px] text-center transition-colors hover:border-[#12607A] hover:bg-[#f2f6fa]"
        @click="fileDemoInput?.click()"
        @dragover.prevent
        @drop.prevent="onFileDemoDrop"
      >
        <button type="button" class="inline-flex items-center gap-2 rounded-lg border border-[#d5dee8] bg-white px-4 py-[9px] text-sm font-semibold text-[#16202e] shadow-sm transition-colors hover:bg-[#f2f6fa]" @click.stop="fileDemoInput?.click()">
          <Upload class="h-4 w-4" /> Upload File(s)
        </button>
        <p class="text-[13px] text-[#8A9BB0]">or Drag files here to upload</p>
        <input ref="fileDemoInput" type="file" multiple class="hidden" @change="onFileDemoPicked" />
      </div>
      <p class="mt-3 text-xs text-[#64758b]">Dropzone accepts click, keyboard, and drag-drop. In production, files upload to the <code class="rounded bg-white px-1.5 py-0.5 text-xs">config-files</code> bucket and appear as removable chips. Try it — this demo reports your selection.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Field Specification</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <tbody class="divide-y divide-[#f1f5f9]">
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Height</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">h-11 (44px) · search h-[46px]</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Radius</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">rounded-[10px]</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Border</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">#d5dee8 → hover #b9c8d8 → focus #12607A</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Focus ring</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">ring-[3px] rgba(18,96,142,.18)</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Error</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">border #C24152 + message text-[12.5px]</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Label</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">text-xs font-medium text-[#64758b], mb-2</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ═══════════════════════ BADGES & STATUS PILLS ═══════════════════════ -->
  <section id="badges" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Badges & Status Pills</h2>
    <p class="mb-8 text-[#64758b]">Pills communicate state at a glance. Every pill pairs color with a text label — never color alone. Rendered by <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">StatusBadge.vue</code> and the pill helpers in <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">lib/documents</code>.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Record Lifecycle (Offboarding / Onboarding)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-x-8 gap-y-5">
        <div v-for="p in recordPills" :key="p.key" class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center whitespace-nowrap rounded-full px-3.5 py-1.5 text-[13px] font-semibold leading-none" :class="p.cls">{{ p.label }}</span>
          <code class="text-xs text-[#8A9BB0]">{{ p.key }}</code>
        </div>
      </div>
      <p class="mt-5 text-xs text-[#64758b]">Note: <code class="rounded bg-white px-1.5 py-0.5 text-xs">sent</code> is labeled "Pending" for human readability. Unknown values fall back to a neutral gray pill.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Task States (Sub-requirements)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-x-8 gap-y-5">
        <div class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center rounded-full bg-[#B0761A] px-3.5 py-1.5 text-[13px] font-semibold leading-none text-white">Pending</span>
          <code class="text-xs text-[#8A9BB0]">pending</code>
        </div>
        <div class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center rounded-full bg-[#177245] px-3.5 py-1.5 text-[13px] font-semibold leading-none text-white">Completed</span>
          <code class="text-xs text-[#8A9BB0]">completed</code>
        </div>
        <div class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center rounded-full bg-[#e5eaf1] px-3.5 py-1.5 text-[13px] font-semibold leading-none text-[#7b8794]">Disabled</span>
          <code class="text-xs text-[#8A9BB0]">disabled · excluded from progress</code>
        </div>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Consultant Lifecycle</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-x-8 gap-y-5">
        <div v-for="p in consultantPills" :key="p.key" class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center whitespace-nowrap rounded-full px-3.5 py-1.5 text-[13px] font-semibold leading-none" :class="p.cls">{{ p.label }}</span>
          <code class="text-xs text-[#8A9BB0]">{{ p.key }}</code>
        </div>
      </div>
      <p class="mt-5 text-xs text-[#64758b]"><code class="rounded bg-white px-1.5 py-0.5 text-xs">offboarding</code> and <code class="rounded bg-white px-1.5 py-0.5 text-xs">offboarded</code> are lifecycle-driven and locked from manual editing. Sourced from <code class="rounded bg-white px-1.5 py-0.5 text-xs">consultantStatusPill()</code>.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Approvals, Assets & Access</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap gap-x-8 gap-y-5">
        <div v-for="p in miscPills" :key="p.key" class="flex flex-col items-start gap-2">
          <span class="inline-flex items-center whitespace-nowrap rounded-full px-3.5 py-1.5 text-[13px] font-semibold leading-none" :class="p.cls">{{ p.label }}</span>
          <code class="text-xs text-[#8A9BB0]">{{ p.key }}</code>
        </div>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Sizes</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-8">
        <div class="flex items-center gap-3">
          <span class="inline-flex items-center rounded-full bg-[#177245] px-2.5 py-1 text-xs font-medium leading-tight text-white">Completed</span>
          <code class="text-xs text-[#8A9BB0]">sm · px-2.5 py-1 text-xs</code>
        </div>
        <div class="flex items-center gap-3">
          <span class="inline-flex items-center rounded-full bg-[#177245] px-3.5 py-1.5 text-[13px] font-semibold leading-none text-white">Completed</span>
          <code class="text-xs text-[#8A9BB0]">md · px-3.5 py-1.5 text-[13px]</code>
        </div>
      </div>
    </div>

    <div class="mt-8 rounded-xl border border-[#B0761A]/20 bg-[#B0761A]/5 p-5">
      <p class="text-sm text-[#8F5E12]"><strong>⚠️ Contrast:</strong> White on amber <code class="rounded bg-white px-1.5 py-0.5 text-xs">#B0761A</code> measures ≈3.9:1 — acceptable for bold pill labels, but for small amber body text use the darker <code class="rounded bg-white px-1.5 py-0.5 text-xs">#8F5E12</code> (as in the Login caps-lock hint).</p>
    </div>
  </section>

  <!-- ═══════════════════════ TABLES & LISTS ═══════════════════════ -->
  <section id="tables" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Tables & Lists</h2>
    <p class="mb-8 text-[#64758b]">Data tables live inside 24px-radius white cards with a tinted header row, fixed column widths, and row hover feedback. Record lists add the signature hover-reveal interaction.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Standard Data Table</h3>
    <div class="overflow-hidden rounded-[24px] border border-[#D7E0EA] bg-white shadow-sm">
      <div class="overflow-x-auto">
        <table class="w-full min-w-[640px] table-fixed text-left text-sm">
          <thead>
            <tr>
              <th class="h-16 w-[34%] whitespace-nowrap border-b border-[#D7E0EA] bg-[#F7FAFC] px-4 text-[14px] font-semibold text-[#16202e]">Consultant</th>
              <th class="h-16 w-[24%] whitespace-nowrap border-b border-[#D7E0EA] bg-[#F7FAFC] px-4 text-[14px] font-semibold text-[#16202e]">Client / Project</th>
              <th class="h-16 w-[18%] whitespace-nowrap border-b border-[#D7E0EA] bg-[#F7FAFC] px-4 text-[14px] font-semibold text-[#16202e]">Status</th>
              <th class="h-16 w-[24%] whitespace-nowrap border-b border-[#D7E0EA] bg-[#F7FAFC] px-4 text-[14px] font-semibold text-[#16202e]">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-[#D7E0EA]">
            <tr v-for="row in tableDemo" :key="row.name" class="transition-colors hover:bg-[#f4f8fb]">
              <td class="px-4 py-4">
                <span class="block font-semibold leading-snug text-[#16202e]">{{ row.name }}</span>
                <span class="mt-0.5 block text-xs text-[#5A6B80]">{{ row.email }}</span>
              </td>
              <td class="px-4 py-4 text-[13px] text-[#475569]">{{ row.client }}</td>
              <td class="px-4 py-4">
                <span class="inline-flex items-center rounded-full px-2.5 py-1 text-xs font-medium leading-tight" :class="row.pill">{{ row.status }}</span>
              </td>
              <td class="px-4 py-4">
                <div class="flex gap-2">
                  <button type="button" class="inline-flex h-9 items-center gap-1.5 rounded-[10px] border border-[#a6c8dc] bg-white px-3.5 text-[13px] font-semibold text-[#0D5F8F] transition-colors hover:bg-[#0D5F8F] hover:text-white" @click="showToast(`Opening ${row.name}…`)">
                    Open <ChevronRight class="h-3.5 w-3.5" />
                  </button>
                  <button type="button" class="inline-flex h-9 items-center gap-1.5 rounded-[10px] border border-[#d5dee8] bg-white px-3.5 text-[13px] font-medium text-[#475569] transition-colors hover:bg-[#f2f6fa]" @click="showToast(`Editing ${row.name}…`)">
                    Edit <Edit class="h-3.5 w-3.5" />
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Hover-Reveal Record Row</h3>
    <div class="overflow-hidden rounded-[24px] border border-[#D7E0EA] bg-white shadow-sm">
      <div class="group flex items-center justify-between gap-4 px-5 py-5 transition-colors hover:bg-[#D7E0EA]">
        <div class="min-w-0">
          <p class="font-semibold text-[#16202e]">Kyay Mon</p>
          <p class="text-xs text-[#5A6B80]">OB-26121 · Senior Business Analyst</p>
        </div>
        <div class="flex items-center gap-4">
          <span class="text-[13px] text-[#475569] transition-opacity duration-200 group-hover:opacity-0">4/7 tasks</span>
          <span class="relative inline-flex items-center">
            <span class="relative z-[2] inline-flex items-center rounded-full bg-[#0E5A8C] px-3.5 py-1.5 text-[13px] font-semibold leading-none text-white transition-transform duration-200 group-hover:-translate-x-[calc(100%+8px)]">In Progress</span>
            <button type="button" class="absolute right-0 inline-flex translate-x-[6px] items-center gap-1.5 whitespace-nowrap rounded-full border border-[#122033] bg-[#F7FAFC] px-3 py-1.5 text-[13px] font-semibold text-[#122033] opacity-0 transition-[opacity,transform] duration-200 hover:bg-[#eef2f7] group-hover:translate-x-0 group-hover:opacity-100" @click="showToast('Opening profile…')">
              Open profile <ExternalLink class="h-3.5 w-3.5" />
            </button>
          </span>
        </div>
      </div>
    </div>
    <p class="mt-3 text-xs text-[#64758b]">Hover the row: progress fades, the status pill slides left, and "Open profile" slides in. In production this applies at ≥701px; on mobile the link is always visible and static.</p>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Empty Table Row</h3>
    <div class="overflow-hidden rounded-[24px] border border-[#D7E0EA] bg-white shadow-sm">
      <div class="flex flex-col items-center gap-1.5 px-6 py-12 text-center">
        <Inbox class="mb-1.5 h-8 w-8 text-[#9aa8ba]" />
        <p class="text-[15px] font-bold text-[#334155]">No matching records</p>
        <p class="text-[13px] text-[#5A6B80]">Try a different keyword, or clear the search.</p>
        <button type="button" class="mt-2.5 rounded-lg border border-[#122033] bg-white px-3.5 py-2 text-[13px] font-semibold text-[#122033] transition-colors hover:bg-[#122033] hover:text-white" @click="showToast('Filters cleared')">Clear search</button>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">List Item (file / asset chip)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <ul class="flex max-w-xl flex-col gap-3">
        <li v-for="f in listDemo" :key="f.id" class="relative flex items-center gap-3 rounded-[10px] border border-[#e2e8f0] bg-white p-3.5">
          <component :is="f.icon" class="h-5 w-5 flex-shrink-0 text-[#8a99a8]" />
          <span class="min-w-0 flex-1">
            <span class="block truncate text-[13.5px] font-semibold text-[#243447]">{{ f.name }}</span>
            <span class="mt-0.5 block text-xs text-[#8a99a8]">{{ f.meta }}</span>
          </span>
          <button type="button" class="h-8 flex-shrink-0 rounded-lg bg-[#dce9f2] px-3.5 text-[13px] font-semibold text-[#23415a] transition-colors hover:bg-[#cddfeb]" @click="showToast(`Opening ${f.name}`)">Open</button>
          <button type="button" aria-label="Remove item" class="absolute -right-2 -top-2 grid h-5 w-5 place-items-center rounded-full bg-[#cdd7de] text-[#3f4a55] transition-colors hover:bg-[#b9c6cf]" @click="removeListItem(f.id)">
            <X class="h-2.5 w-2.5" />
          </button>
        </li>
        <li v-if="!listDemo.length" class="rounded-[10px] border-[1.5px] border-dashed border-[#d5dee7] px-4 py-[18px] text-[13px] text-[#8a99a8]">
          All items removed. <button type="button" class="font-semibold text-[#12607A] hover:underline" @click="resetListDemo">Reset demo</button>
        </li>
      </ul>
    </div>

    <div class="mt-8 rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
      <p class="text-sm text-[#12607A]"><strong>✓ Rules:</strong> Use <code class="rounded bg-white px-1.5 py-0.5 text-xs">table-fixed</code> with percentage widths, wrap in <code class="rounded bg-white px-1.5 py-0.5 text-xs">overflow-x-auto</code> with a <code class="rounded bg-white px-1.5 py-0.5 text-xs">min-w</code>, keep headers <code class="rounded bg-white px-1.5 py-0.5 text-xs">whitespace-nowrap</code>, and always render an empty-state row with a recovery action.</p>
    </div>
  </section>

  <!-- ═══════════════════════ CARDS & PROFILES ═══════════════════════ -->
  <section id="cards" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Cards & Profiles</h2>
    <p class="mb-8 text-[#64758b]">Cards group related information on white surfaces with 1px borders and small shadows. Profile heroes combine an initials avatar, identity, status, and actions.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Metric Cards</h3>
    <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
      <div v-for="m in metricDemo" :key="m.title" class="rounded-xl border border-[#e2e8f0] bg-white p-5 shadow-sm">
        <div class="flex items-center justify-between">
          <div class="grid h-10 w-10 place-items-center rounded-xl" :class="m.chip">
            <component :is="m.icon" class="h-5 w-5" />
          </div>
        </div>
        <p class="mt-4 text-[28px] font-bold leading-none tracking-tight text-[#16202e]">{{ m.value }}</p>
        <p class="mt-2 text-[13px] font-medium text-[#8A9BB0]">{{ m.title }}</p>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Brand Progress Card</h3>
    <div class="max-w-xs rounded-xl border border-[#12607A] bg-[#12607A] px-5 pb-5 pt-4 shadow-sm">
      <div class="flex items-start justify-between gap-3">
        <span class="text-sm font-medium text-white">Overall Progress</span>
        <SlidersHorizontal class="mt-px h-[18px] w-[18px] flex-shrink-0 text-white/90" />
      </div>
      <p class="mt-3.5 text-[21px] font-bold leading-none tracking-[-0.01em] text-white">{{ checklistPercent }}%</p>
      <p class="mt-1.5 text-xs leading-snug text-white/80">{{ checklistDone }} of {{ checklistActive }} active tasks complete</p>
    </div>
    <p class="mt-3 text-xs text-[#64758b]">The teal card anchors every record profile's metric row. It stays in sync with the live checklist demo below.</p>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Profile Hero & Info Grid</h3>
    <div class="rounded-2xl border border-[#e2e8f0] bg-white p-6 shadow-sm">
      <div class="flex flex-wrap items-start justify-between gap-6">
        <div class="flex items-start gap-[18px]">
          <div class="grid h-[72px] w-[72px] flex-none place-items-center rounded-full bg-[#12607A] text-2xl font-semibold text-white">TA</div>
          <div class="min-w-0">
            <div class="flex flex-wrap items-center gap-3">
              <h4 class="text-2xl font-semibold leading-tight text-[#16202e]">Tricia Almodiente</h4>
              <span class="inline-flex items-center rounded-full bg-[#177245] px-2.5 py-1 text-xs font-medium leading-tight text-white">Active</span>
            </div>
            <p class="mt-1.5 text-[14.5px] leading-snug text-[#64758b]">HRBP, Southeast Asia · tricia.almodiente@geco.asia</p>
            <p class="mt-2 flex items-center gap-[7px] text-sm text-[#64758b]">
              <ShieldCheck class="h-4 w-4 flex-shrink-0" /> GECO Asia / People Operations
            </p>
          </div>
        </div>
        <button type="button" class="inline-flex h-11 items-center gap-[9px] rounded-[10px] border border-[#0D5F8F] bg-white px-[18px] text-[14.5px] font-medium text-[#0D5F8F] transition-colors hover:bg-[#F2F7FA]" @click="showToast('Edit profile…')">
          <Edit class="h-4 w-4" /> Edit
        </button>
      </div>
      <dl class="mt-[22px] grid grid-cols-1 gap-x-8 gap-y-6 rounded-xl bg-[#EEF4F8] px-7 py-6 sm:grid-cols-2 lg:grid-cols-4">
        <div class="flex flex-col gap-1"><dt class="text-xs font-medium text-[#64758b]">Department</dt><dd class="text-[15px] font-semibold text-[#16202e]">People Operations</dd></div>
        <div class="flex flex-col gap-1"><dt class="text-xs font-medium text-[#64758b]">Country</dt><dd class="text-[15px] font-semibold text-[#16202e]">Philippines</dd></div>
        <div class="flex flex-col gap-1"><dt class="text-xs font-medium text-[#64758b]">Engagement Start</dt><dd class="text-[15px] font-semibold text-[#16202e]">Jan 15, 2024</dd></div>
        <div class="flex flex-col gap-1"><dt class="text-xs font-medium text-[#64758b]">Engagement End</dt><dd class="text-[15px] font-semibold text-[#16202e]">—</dd></div>
      </dl>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Tabs</h3>
    <div class="rounded-2xl border border-[#e2e8f0] bg-white shadow-sm">
      <div class="flex gap-1 border-b border-[#e2e8f0] px-4 pt-3">
        <button
          v-for="t in tabsDemoItems"
          :key="t.key"
          type="button"
          class="rounded-t-[10px] px-4 py-2.5 text-[13.5px] font-semibold transition-colors"
          :class="tabsDemo === t.key ? 'border border-b-0 border-[#e2e8f0] bg-[#f4f8fb] text-[#16202e]' : 'text-[#8A9BB0] hover:text-[#16202e]'"
          @click="tabsDemo = t.key"
        >
          {{ t.label }}
        </button>
      </div>
      <div class="p-6 text-sm text-[#475569]">
        <template v-if="tabsDemo === 'docs'">
          <p class="font-semibold text-[#16202e]">Document Vault</p>
          <p class="mt-1 text-[13px] text-[#64758b]">Contracts, IDs, visas and NDAs with expiry tracking. 6 documents on file · 1 expiring soon.</p>
        </template>
        <template v-else>
          <p class="font-semibold text-[#16202e]">Offboarding Records</p>
          <p class="mt-1 text-[13px] text-[#64758b]">OB-26121 · In Progress · Last working day Dec 19, 2026.</p>
        </template>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Info Field Primitive</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="grid max-w-lg grid-cols-2 gap-6">
        <div>
          <div class="text-xs font-medium uppercase tracking-wide text-[#8A9BB0]">Assigned HR</div>
          <div class="mt-1 text-sm font-medium text-[#16202e]">Mika Santos</div>
        </div>
        <div>
          <div class="text-xs font-medium uppercase tracking-wide text-[#8A9BB0]">Contract Group</div>
          <div class="mt-1 text-sm font-medium text-[#16202e]">—</div>
        </div>
      </div>
      <p class="mt-4 text-xs text-[#64758b]"><code class="rounded bg-white px-1.5 py-0.5 text-xs">InfoField.vue</code> — uppercase muted label, medium value, em-dash fallback for null.</p>
    </div>
  </section>

  <!-- ═══════════════════════ CHECKLISTS ═══════════════════════ -->
  <section id="checklists" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Checklists</h2>
    <p class="mb-8 text-[#64758b]">The heart of the product: requirement groups containing sub-requirement tasks. Group status is derived from task states — never stored. This demo is fully live.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Requirement Group (live)</h3>
    <div class="rounded-2xl border border-[#e2e8f0] bg-white p-6 shadow-sm">
      <div class="flex flex-wrap items-start justify-between gap-4">
        <div class="min-w-0">
          <div class="flex flex-wrap items-center gap-2.5">
            <h4 class="text-lg font-semibold leading-tight text-[#16202e]">Timesheets & Billing Closure</h4>
            <span class="inline-flex items-center rounded-full px-2.5 py-1 text-xs font-medium leading-tight" :class="checklistGroupPill.cls">{{ checklistGroupPill.label }}</span>
          </div>
          <p class="mt-1.5 max-w-[70ch] text-sm leading-relaxed text-[#64758b]">Close out all billing artifacts before the last working day.</p>
        </div>
        <button type="button" class="inline-flex items-center gap-2 rounded-[10px] border border-[#0D5F8F] bg-[#0D5F8F] px-3.5 py-2.5 text-[13px] font-medium text-white transition-colors hover:border-[#198754] hover:bg-[#198754]" @click="addDemoTask">
          Add Task <Plus class="h-3.5 w-3.5" />
        </button>
      </div>

      <button
        type="button"
        class="mt-4 flex w-full items-center justify-between gap-3 rounded-lg bg-[#f4f8fb] px-3.5 py-[11px] text-left transition-colors hover:bg-[#e9eef5]"
        :aria-expanded="checklistExpanded"
        @click="checklistExpanded = !checklistExpanded"
      >
        <span class="flex items-center gap-[9px] text-[13px] font-medium text-[#243447]">
          <SlidersHorizontal class="h-4 w-4 flex-shrink-0 text-[#5b6b7a]" />
          {{ checklistDone }} of {{ checklistActive }} completed
        </span>
        <span class="flex items-center gap-[7px] text-[13px] font-medium text-[#8a99a8]">
          {{ checklistExpanded ? 'Hide tasks' : 'View tasks' }}
          <ChevronDown class="h-4 w-4 flex-shrink-0 transition-transform duration-200" :class="checklistExpanded ? '-rotate-90' : 'rotate-90'" />
        </span>
      </button>

      <div v-show="checklistExpanded" class="mt-4 flex flex-col gap-4">
        <div v-for="task in checklistTasks" :key="task.id" class="rounded-xl border border-[#e6edf3] bg-[#EEF4F8] p-5">
          <div class="flex flex-wrap items-center justify-between gap-4">
            <div class="flex flex-wrap items-center gap-2.5">
              <h5 class="text-base font-semibold text-[#16202e]">{{ task.title }}</h5>
              <span class="inline-flex items-center rounded-full px-2.5 py-1 text-xs font-medium leading-tight" :class="taskPill(task.status).cls">{{ taskPill(task.status).label }}</span>
            </div>
            <div v-if="task.status !== 'disabled'" class="ml-auto flex flex-wrap gap-2.5">
              <button
                type="button"
                class="inline-flex h-9 items-center gap-[7px] rounded-[9px] border px-3.5 text-[13.5px] font-semibold transition-colors"
                :class="task.status === 'pending' ? 'border-[#b7791f] bg-[#b7791f] text-white hover:bg-[#97641a]' : 'border-[#d5dee7] bg-white text-[#5c7285] hover:bg-[#f4f8fb]'"
                @click="task.status = 'pending'"
              >
                Reopen <Undo2 class="h-[15px] w-[15px]" />
              </button>
              <button
                type="button"
                class="inline-flex h-9 items-center gap-[7px] rounded-[9px] border px-3.5 text-[13.5px] font-semibold transition-colors"
                :class="task.status === 'completed' ? 'border-[#198754] bg-[#198754] text-white hover:bg-[#146c43]' : 'border-[#d5dee7] bg-white text-[#5c7285] hover:bg-[#f4f8fb]'"
                @click="task.status = 'completed'"
              >
                Mark Complete <CheckCircle class="h-[15px] w-[15px]" />
              </button>
            </div>
          </div>
          <div v-if="task.instructions" class="mt-4">
            <span class="mb-1.5 block text-xs font-semibold text-[#64758b]">Instructions</span>
            <p class="rounded-[10px] border border-[#e2e8f0] bg-[#fbfdfe] px-4 py-3 text-sm leading-relaxed text-[#243447]">{{ task.instructions }}</p>
          </div>
          <div v-if="task.url" class="mt-3">
            <span class="mb-1.5 block text-xs font-semibold text-[#64758b]">Resource Link</span>
            <p class="rounded-[10px] border border-[#e2e8f0] bg-[#fbfdfe] px-4 py-3 text-sm leading-relaxed">
              <a :href="task.url" target="_blank" rel="noopener" class="break-all text-[#1f6f9f] hover:underline">{{ task.url }}</a>
            </p>
          </div>
        </div>
      </div>

      <div class="mt-5">
        <div class="flex items-center justify-between text-[13px] font-medium">
          <span class="text-[#475569]">{{ checklistDone }} of {{ checklistActive }} tasks complete</span>
          <span class="font-semibold text-[#12607A]">{{ checklistPercent }}%</span>
        </div>
        <div class="mt-2 h-2.5 w-full overflow-hidden rounded-full bg-[#e2e8f0]">
          <div class="h-full rounded-full bg-[#0D5F8F] transition-all duration-300" :style="{ width: `${checklistPercent}%` }"></div>
        </div>
      </div>
    </div>

    <div class="mt-8 rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
      <p class="text-sm text-[#12607A]"><strong>✓ Derived status rule:</strong> all active tasks completed → <strong>Completed</strong> · some completed → <strong>In Progress</strong> · none → <strong>Pending</strong>. Disabled tasks are excluded from every count. Completing the final task on the portal finalizes the record and flips the consultant's lifecycle status.</p>
    </div>
  </section>

  <!-- ═══════════════════════ MODALS & OVERLAYS ═══════════════════════ -->
  <section id="modals" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Modals & Overlays</h2>
    <p class="mb-8 text-[#64758b]">All modals share one shell: teleported to <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">body</code>, navy scrim with backdrop blur, 24px radius, scrollable body, Esc to close, body scroll locked, first field auto-focused.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Live Demo</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <button type="button" class="inline-flex h-10 items-center gap-2 rounded-[10px] bg-[#12607A] px-5 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-[#0E4C63]" @click="modalDemoOpen = true">
        <BriefcaseBusiness class="h-4 w-4" /> Open demo modal
      </button>
      <p class="mt-3 text-xs text-[#64758b]">Opens the standard 520px shell. Try Esc, the × button, or clicking the scrim — all close it.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Inline Destructive Confirm</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div v-if="inlineConfirm" role="group" aria-label="Confirm deletion" class="inline-flex items-center gap-3 rounded-lg border border-[#e4b4b4] bg-white px-3.5 py-2.5 text-[13px] font-medium text-[#C24152]">
        <span class="font-semibold">Are you sure?</span>
        <button type="button" class="font-medium text-[#C24152] hover:underline" @click="inlineConfirm = false; showToast('Item deleted — undo available for 3s')">Yes</button>
        <button type="button" class="font-medium text-[#C24152] hover:underline" @click="inlineConfirm = false">No</button>
      </div>
      <button v-else type="button" class="inline-flex items-center gap-2 rounded-[10px] border border-[#e4b4b4] bg-white px-5 py-2.5 text-[13px] font-semibold text-[#c14b4b] transition-colors hover:bg-[#C24152] hover:text-white" @click="inlineConfirm = true">
        Delete <Trash2 class="h-3.5 w-3.5" />
      </button>
      <p class="mt-3 text-xs text-[#64758b]">Row-level deletes swap the action buttons for an inline Yes/No group and dim the target row — no modal needed. Reserve modals for record-level destructive actions.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Shell Specification</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <tbody class="divide-y divide-[#f1f5f9]">
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Scrim</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">rgba(18,32,51,.45) + backdrop-blur-[3px]</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Widths</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">760 forms · 600/560 assets · 520 meta · 460 confirm</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Height</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">max-h-[calc(100dvh-48px)], inner body scrolls</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Behavior</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">Esc close · scroll lock · focus first field · @click.self close</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">A11y</td><td class="px-5 py-3 font-mono text-xs text-[#64758b]">role="dialog" aria-modal aria-labelledby</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ═══════════════════════ FEEDBACK & ALERTS ═══════════════════════ -->
  <section id="feedback" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Feedback & Alerts</h2>
    <p class="mb-8 text-[#64758b]">Three tiers of feedback: transient toasts for action results, persistent banners for blocking conditions, and undo bands for reversible deletes.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]Banners">Banners</h3>
    <div class="space-y-4">
      <div role="status" class="flex items-start gap-3 rounded-xl border border-[#bfe3d0] bg-[#eaf6ef] px-4 py-3 text-[13.5px] font-medium text-[#177245]">
        <CheckCircle class="mt-0.5 h-4 w-4 flex-shrink-0" />
        <p>This offboarding is completed — the checklist is read-only.</p>
      </div>
      <div class="flex items-start gap-3 rounded-xl border border-[#e4b4b4] bg-[#FDF5F6] px-4 py-3 text-[13.5px] text-[#B3373F]">
        <AlertTriangle class="mt-0.5 h-4 w-4 flex-shrink-0" />
        <p><span class="font-semibold">Action Required:</span> unapproved timesheets end before the Last Working Day. Archiving is blocked until they are approved.</p>
      </div>
      <div class="flex items-start gap-3 rounded-xl border border-[#B0761A]/25 bg-[#B0761A]/5 px-4 py-3 text-[13.5px] text-[#8F5E12]">
        <AlertCircle class="mt-0.5 h-4 w-4 flex-shrink-0" />
        <p><span class="font-semibold">Heads up:</span> this consultant is on bench. Engagement dates may need review.</p>
      </div>
      <div class="flex items-start gap-3 rounded-xl border border-[#12607A]/25 bg-[#12607A]/5 px-4 py-3 text-[13.5px] text-[#12607A]">
        <Info class="mt-0.5 h-4 w-4 flex-shrink-0" />
        <p>On create, every active configuration checklist is snapshotted into the new record.</p>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Toast (live)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <button type="button" class="inline-flex h-10 items-center gap-2 rounded-[10px] bg-[#12607A] px-5 text-sm font-semibold text-white transition-colors hover:bg-[#0E4C63]" @click="showToast('Timesheet approved.')">
        <Check class="h-4 w-4" /> Show toast
      </button>
      <p class="mt-3 text-xs text-[#64758b]">Fixed bottom-right, ink background, <code class="rounded bg-white px-1.5 py-0.5 text-xs">role="status" aria-live="polite"</code>, auto-dismisses after 3–4 seconds.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Undo Band (live)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div v-if="undoItemVisible" class="mb-4 flex max-w-md items-center gap-3 rounded-[10px] border border-[#e2e8f0] bg-white p-3.5">
        <FileText class="h-5 w-5 flex-shrink-0 text-[#8a99a8]" />
        <span class="flex-1 text-[13.5px] font-semibold text-[#243447]">Final Timesheet Approval</span>
        <button type="button" class="inline-flex items-center gap-2 rounded-lg border border-[#dc9797] bg-white px-3.5 py-2 text-[13px] font-medium text-[#c14b4b] transition-colors hover:bg-[#C24152] hover:text-white" @click="undoDelete">
          <Trash2 class="h-3.5 w-3.5" /> Delete
        </button>
      </div>
      <div v-if="undoActive" role="status" aria-live="polite" class="flex max-w-md min-h-[56px] flex-wrap items-center justify-center gap-1.5 rounded-[10px] bg-[#d7e0ea] px-4 py-3 text-sm font-medium text-[#16202e]">
        <span class="font-semibold">Item deleted</span>
        <button type="button" class="font-semibold text-[#12607A] hover:underline" @click="undoRestore">(undo)</button>
        <span class="ml-2 text-xs text-[#5A6B80]">commits in {{ undoSeconds }}s</span>
      </div>
      <p class="mt-3 text-xs text-[#64758b]">Production pattern: the DB row deletes immediately, storage cleanup is deferred until the 3-second window closes, and undo re-inserts with the original IDs.</p>
    </div>
  </section>

  <!-- ═══════════════════════ PROGRESS INDICATORS ═══════════════════════ -->
  <section id="progress" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Progress Indicators</h2>
    <p class="mb-8 text-[#64758b]">Progress is always expressed as completed / active tasks with a percentage. Bars animate width changes over 300ms.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Progress Strip (live)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="max-w-xl">
        <div class="flex items-center justify-between text-[13px] font-medium">
          <span class="text-[#475569]">{{ Math.round(progressDemo * 0.07) }} of 7 tasks complete</span>
          <span class="font-semibold text-[#12607A]">{{ progressDemo }}%</span>
        </div>
        <div class="mt-2 h-2.5 w-full overflow-hidden rounded-full bg-[#e2e8f0]">
          <div class="h-full rounded-full bg-[#0D5F8F] transition-all duration-300" :style="{ width: `${progressDemo}%` }"></div>
        </div>
        <label class="mt-5 block">
          <span class="mb-2 block text-xs font-medium text-[#64758b]">Drag to preview</span>
          <input v-model.number="progressDemo" type="range" min="0" max="100" class="w-full accent-[#12607A]" />
        </label>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Spinners & Loading</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-10">
        <div class="flex items-center gap-2.5 text-sm text-[#8A9BB0]">
          <span class="h-4 w-4 animate-spin rounded-full border-2 border-[#12607A] border-t-transparent" aria-hidden="true"></span>
          Loading consultant…
        </div>
        <div class="flex items-center gap-2.5 text-sm text-[#8A9BB0]">
          <span class="h-5 w-5 animate-spin rounded-full border-2 border-[#12607A] border-t-transparent" aria-hidden="true"></span>
          Loading timesheets...
        </div>
        <div class="flex items-center gap-2 text-sm font-semibold text-white">
          <span class="inline-flex h-9 items-center gap-2 rounded-[10px] bg-[#12607A] px-4 opacity-80">
            <span class="h-4 w-4 animate-spin rounded-full border-2 border-white/30 border-t-white" aria-hidden="true"></span>
            Saving…
          </span>
        </div>
      </div>
      <p class="mt-4 text-xs text-[#64758b]">Brand-teal ring on light surfaces, white ring inside primary buttons. Disable the triggering button while its spinner runs.</p>
    </div>
  </section>

  <!-- ═══════════════════════ PAGINATION ═══════════════════════ -->
  <section id="pagination" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Pagination</h2>
    <p class="mb-8 text-[#64758b]">Client-side windowed pagination with ellipsis. Page size is 10 for record lists and 8 for the accounts table. This demo pages 95 sample records live.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Live Demo</h3>
    <div class="overflow-hidden rounded-[24px] border border-[#D7E0EA] bg-white shadow-sm">
      <div class="px-6 py-5 text-sm text-[#475569]">
        <p class="font-semibold text-[#16202e]">Consultant roster (sample)</p>
        <p class="mt-1 text-[13px] text-[#64758b]">Rows {{ pageRangeStart }}–{{ pageRangeEnd }} would render here. Use the controls below.</p>
      </div>
      <div class="flex flex-wrap items-center justify-between gap-3 border-t border-[#D7E0EA] px-6 py-3.5">
        <span class="text-[12.5px] text-[#8A9BB0]">Showing {{ pageRangeStart }}–{{ pageRangeEnd }} of 95 records</span>
        <div class="flex items-center gap-1.5">
          <button type="button" :disabled="demoPage === 1" aria-label="Previous page" class="grid h-9 w-9 place-items-center rounded-[10px] border border-[#d5dee8] bg-white text-[#475569] transition-colors hover:bg-[#f2f6fa] disabled:cursor-not-allowed disabled:opacity-45" @click="demoPage--">
            <ChevronLeft class="h-4 w-4" />
          </button>
          <template v-for="(p, idx) in demoPageButtons" :key="idx">
            <span v-if="p === '…'" class="px-1 text-[13px] text-[#b9c6d2]">…</span>
            <button
              v-else
              type="button"
              :aria-current="p === demoPage ? 'page' : undefined"
              class="h-9 min-w-[36px] rounded-[10px] border px-2 text-[13px] font-semibold transition-colors"
              :class="p === demoPage ? 'border-[#12607A] bg-[#12607A] text-white' : 'border-[#d5dee8] bg-white text-[#475569] hover:bg-[#f2f6fa]'"
              @click="demoPage = Number(p)"
            >
              {{ p }}
            </button>
          </template>
          <button type="button" :disabled="demoPage === demoTotalPages" aria-label="Next page" class="grid h-9 w-9 place-items-center rounded-[10px] border border-[#d5dee8] bg-white text-[#475569] transition-colors hover:bg-[#f2f6fa] disabled:cursor-not-allowed disabled:opacity-45" @click="demoPage++">
            <ChevronRight class="h-4 w-4" />
          </button>
        </div>
      </div>
    </div>

    <div class="mt-8 rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
      <p class="text-sm text-[#12607A]"><strong>✓ Behavior rules:</strong> show all pages when ≤7, otherwise window around the current page with ellipsis · reset to page 1 whenever search or filters change · clamp the page if the result set shrinks · mark the active page with <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-current="page"</code>.</p>
    </div>
  </section>

  <!-- ═══════════════════════ NOTIFICATIONS ═══════════════════════ -->
  <section id="notifications" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Notifications</h2>
    <p class="mb-8 text-[#64758b]">The header bell surfaces the latest activity from other users — approvals, rejections, submissions, and creations — with relative timestamps. Live demo below.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Bell & Dropdown (live)</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="relative inline-block">
        <button
          type="button"
          class="relative grid h-10 w-10 place-items-center rounded-full border border-[#e4eaf0] bg-white text-[#64758b] transition-colors hover:bg-[#f6f9fc] hover:text-[#16202e]"
          :aria-expanded="notifOpen"
          aria-label="Open notifications"
          @click="notifOpen = !notifOpen"
        >
          <Bell class="h-4 w-4" />
          <span v-if="notifItems.length" class="absolute -right-1 -top-1 flex h-4 min-w-[16px] items-center justify-center rounded-full bg-[#C24152] px-1 text-[10px] font-bold text-white ring-2 ring-white">
            {{ notifItems.length > 9 ? '9+' : notifItems.length }}
          </span>
        </button>
        <div v-if="notifOpen" role="menu" aria-label="Notifications" class="absolute left-0 top-[calc(100%+8px)] z-40 w-[340px] overflow-hidden rounded-[12px] border border-[#e4eaf0] bg-white shadow-lg">
          <div class="flex items-center justify-between border-b border-[#f1f5f9] px-4 py-3">
            <h4 class="text-sm font-semibold text-[#16202e]">Notifications</h4>
            <button v-if="notifItems.length" type="button" class="text-xs font-medium text-[#12607A] hover:underline" @click="notifItems = []">Mark all as read</button>
          </div>
          <div class="max-h-[360px] overflow-y-auto">
            <ul v-if="notifItems.length" class="divide-y divide-[#f1f5f9]">
              <li v-for="n in notifItems" :key="n.id" class="flex gap-3 px-4 py-3 transition-colors hover:bg-[#f8fafc]">
                <div class="mt-0.5 grid h-8 w-8 flex-none place-items-center rounded-full" :class="n.bg">
                  <component :is="n.icon" class="h-3.5 w-3.5" :class="n.color" />
                </div>
                <div class="min-w-0 flex-1">
                  <p class="text-[13px] leading-snug text-[#16202e]"><span class="font-semibold">{{ n.actor }}</span> {{ n.message }}</p>
                  <p class="mt-1 text-[11px] text-[#8A9BB0]">{{ n.time }}</p>
                </div>
              </li>
            </ul>
            <div v-else class="px-4 py-8 text-center">
              <Bell class="mx-auto h-8 w-8 text-[#d5dee8]" />
              <p class="mt-2 text-sm font-medium text-[#8A9BB0]">No new notifications</p>
              <p class="mt-1 text-xs text-[#b9c6d2]">You're all caught up!</p>
              <button type="button" class="mt-3 text-xs font-semibold text-[#12607A] hover:underline" @click="resetNotifDemo">Reset demo</button>
            </div>
          </div>
        </div>
      </div>
      <div v-if="notifOpen" class="fixed inset-0 z-30" @click="notifOpen = false"></div>
      <p class="mt-4 text-xs text-[#64758b]">Badge caps at 9+. In production, read state is session-local; the feed excludes your own actions and resolves actor names via a two-step fetch (logs → profiles) to avoid PostgREST join issues.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Action → Icon Mapping</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Action contains</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Icon</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Tone</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3 font-mono text-xs">approved</td><td class="px-5 py-3"><CheckCheck class="h-4 w-4 text-[#177245]" /></td><td class="px-5 py-3 text-[#177245]">Success</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">rejected / reverted</td><td class="px-5 py-3"><UserMinus class="h-4 w-4 text-[#C24152]" /></td><td class="px-5 py-3 text-[#C24152]">Danger</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">submitted / created</td><td class="px-5 py-3"><UserPlus class="h-4 w-4 text-[#12607A]" /></td><td class="px-5 py-3 text-[#12607A]">Brand</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">timesheet / leave</td><td class="px-5 py-3"><Calendar class="h-4 w-4 text-[#12607A]" /></td><td class="px-5 py-3 text-[#12607A]">Brand</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">default</td><td class="px-5 py-3"><FileText class="h-4 w-4 text-[#12607A]" /></td><td class="px-5 py-3 text-[#12607A]">Brand</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ═══════════════════════ EMPTY & LOADING STATES ═══════════════════════ -->
  <section id="states" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Empty & Loading States</h2>
    <p class="mb-8 text-[#64758b]">Every surface has a designed empty state: an icon, a plain-language title, and a next step. Never leave a blank region.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Full Empty State</h3>
    <div class="flex flex-col items-center gap-3 rounded-2xl border border-[#e2e8f0] bg-white px-8 py-16 text-center shadow-sm">
      <Inbox class="h-10 w-10 text-[#9aa8ba]" />
      <h4 class="text-lg font-semibold text-[#16202e]">No offboarding checklist yet</h4>
      <p class="max-w-[46ch] text-sm leading-relaxed text-[#8A9BB0]">Your HR representative will send your offboarding checklist once it is prepared. You'll see it here the moment it arrives.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Dashed Placeholder & Caught-Up State</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <p class="rounded-[10px] border-[1.5px] border-dashed border-[#d5dee7] px-4 py-[18px] text-[13px] text-[#8a99a8]">No files uploaded yet for this task.</p>
      <div class="rounded-xl border-[1.5px] border-dashed border-[#d5dee7] p-6 text-center">
        <p class="text-sm font-medium text-[#177245]">🎉 All caught up!</p>
        <p class="mt-1 text-xs text-[#8A9BB0]">No pending approvals right now.</p>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Loading Row</h3>
    <div class="overflow-hidden rounded-[24px] border border-[#D7E0EA] bg-white shadow-sm">
      <div class="flex h-32 items-center justify-center gap-2.5 text-sm text-[#8A9BB0]">
        <span class="h-5 w-5 animate-spin rounded-full border-2 border-[#12607A] border-t-transparent" aria-hidden="true"></span>
        Loading timesheets...
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ ACTION CENTER ═══════════════════════ -->
  <section id="action-center" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Action Center</h2>
    <p class="mb-8 text-[#64758b]">The dashboard pattern that turns analytics into work: two cards listing what needs attention this week, each row deep-linking to the exact record.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Pattern Demo</h3>
    <div class="grid gap-6 lg:grid-cols-2">
      <div class="rounded-2xl border border-[#e2e8f0] bg-white p-6 shadow-sm">
        <div class="mb-5 flex items-center justify-between">
          <h4 class="text-[15px] font-semibold text-[#16202e]">Pending Approvals</h4>
          <span class="inline-flex h-6 min-w-[24px] items-center justify-center rounded-full bg-[#B0761A]/10 px-2 text-xs font-bold text-[#B0761A]">2</span>
        </div>
        <ul class="flex flex-col gap-3">
          <li class="flex items-center justify-between rounded-xl border border-[#f1f5f9] bg-[#fafbfc] p-3.5 transition-colors hover:bg-[#f1f5f9]">
            <div class="flex min-w-0 items-center gap-3">
              <div class="grid h-9 w-9 flex-none place-items-center rounded-full bg-[#B0761A]/10 text-[#B0761A]"><Clock class="h-4 w-4" /></div>
              <div class="min-w-0">
                <p class="truncate text-[13.5px] font-semibold text-[#16202e]">Kyay Mon</p>
                <p class="truncate text-xs text-[#8A9BB0]">80 hrs ending Dec 6, 2026</p>
              </div>
            </div>
            <button type="button" class="flex-none rounded-lg border border-[#d5dee8] bg-white px-3 py-1.5 text-xs font-semibold text-[#475569] hover:bg-[#f2f6fa]" @click="showToast('Opening Time & Leave…')">Review</button>
          </li>
          <li class="flex items-center justify-between rounded-xl border border-[#f1f5f9] bg-[#fafbfc] p-3.5 transition-colors hover:bg-[#f1f5f9]">
            <div class="flex min-w-0 items-center gap-3">
              <div class="grid h-9 w-9 flex-none place-items-center rounded-full bg-[#B0761A]/10 text-[#B0761A]"><Clock class="h-4 w-4" /></div>
              <div class="min-w-0">
                <p class="truncate text-[13.5px] font-semibold text-[#16202e]">Angela Reyes</p>
                <p class="truncate text-xs text-[#8A9BB0]">Sick leave starting Dec 14, 2026</p>
              </div>
            </div>
            <button type="button" class="flex-none rounded-lg border border-[#d5dee8] bg-white px-3 py-1.5 text-xs font-semibold text-[#475569] hover:bg-[#f2f6fa]" @click="showToast('Opening Time & Leave…')">Review</button>
          </li>
        </ul>
      </div>
      <div class="rounded-2xl border border-[#e2e8f0] bg-white p-6 shadow-sm">
        <div class="mb-5 flex items-center justify-between">
          <h4 class="text-[15px] font-semibold text-[#16202e]">Upcoming Last Working Days</h4>
          <span class="inline-flex h-6 min-w-[24px] items-center justify-center rounded-full bg-[#12607A]/10 px-2 text-xs font-bold text-[#12607A]">1</span>
        </div>
        <ul class="flex flex-col gap-3">
          <li class="flex items-center justify-between rounded-xl border border-[#f1f5f9] bg-[#fafbfc] p-3.5 transition-colors hover:bg-[#f1f5f9]">
            <div class="flex min-w-0 items-center gap-3">
              <div class="grid h-9 w-9 flex-none place-items-center rounded-full bg-[#12607A]/10 text-[#12607A]"><CalendarClock class="h-4 w-4" /></div>
              <div class="min-w-0">
                <p class="truncate text-[13.5px] font-semibold text-[#16202e]">Daniel Ong</p>
                <p class="truncate text-xs text-[#8A9BB0]">OB-26123 · LWD: Dec 16, 2026</p>
              </div>
            </div>
            <button type="button" class="flex-none rounded-lg border border-[#d5dee8] bg-white px-3 py-1.5 text-xs font-semibold text-[#475569] hover:bg-[#f2f6fa]" @click="showToast('Opening profile…')">View Profile</button>
          </li>
        </ul>
      </div>
    </div>

    <div class="mt-8 overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Card</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Data source</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Deep link</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3">Pending Approvals</td><td class="px-5 py-3 font-mono text-xs">timesheets + leave_requests · status = submitted</td><td class="px-5 py-3 font-mono text-xs">/time-leave</td></tr>
          <tr><td class="px-5 py-3">Upcoming LWDs</td><td class="px-5 py-3 font-mono text-xs">offboardings · sent/in_progress · LWD within 7 days</td><td class="px-5 py-3 font-mono text-xs">/offboarding-employees/:id</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ═══════════════════════ EXIT CRITERIA VALIDATOR ═══════════════════════ -->
  <section id="exit-criteria" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Exit Criteria Validator</h2>
    <p class="mb-8 text-[#64758b]">Offboarding records cannot be archived while any timesheet ending on or before the Last Working Day is unapproved. The gate is enforced by <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">hasUnapprovedTimesheets(consultantId, lwd)</code>. Simulate it live:</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Interactive Simulation</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-4">
        <button
          type="button"
          role="switch"
          :aria-checked="exitBlocked"
          aria-label="Simulate unapproved timesheets"
          class="relative inline-block h-3 w-5 flex-shrink-0 cursor-pointer rounded-full transition-colors duration-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#198754] focus-visible:ring-offset-2"
          :class="exitBlocked ? 'bg-[#C24152]' : 'bg-[#e2e8f0]'"
          @click="exitBlocked = !exitBlocked"
        >
          <span class="absolute left-0 top-0 h-3 w-3 rounded-full border bg-white shadow-sm transition-transform duration-300" :class="exitBlocked ? 'translate-x-2 border-[#C24152]' : 'translate-x-0 border-[#cbd5e1]'"></span>
        </button>
        <span class="text-sm font-medium text-[#16202e]">Unapproved timesheets before LWD: <strong>{{ exitBlocked ? 'Yes' : 'No' }}</strong></span>
        <button type="button" class="ml-auto inline-flex h-10 items-center gap-2 rounded-[10px] border border-[rgba(179,55,63,.45)] bg-white px-5 text-sm font-semibold text-[#B3373F] transition-colors hover:bg-[#FDF5F6]" @click="attemptArchive">
          <ShieldCheck class="h-4 w-4" /> Attempt archive
        </button>
      </div>

      <div v-if="exitBlocked" class="mt-6 rounded-2xl border border-[#e4b4b4] bg-[#FDF5F6] p-6">
        <div class="flex items-start gap-4">
          <div class="grid h-10 w-10 flex-none place-items-center rounded-full bg-[#FDF5F6] text-[#B3373F]">
            <AlertTriangle class="h-5 w-5" />
          </div>
          <div class="flex-1">
            <h4 class="text-[15px] font-semibold text-[#B3373F]">Action Required: Unapproved Timesheets</h4>
            <p class="mt-1 text-[13.5px] leading-relaxed text-[#B3373F]/90">
              This offboarding cannot be completed because there are unapproved timesheets ending on or before the Last Working Day (Dec 19, 2026). Review and approve them in Time & Leave.
            </p>
          </div>
        </div>
      </div>
      <p class="mt-4 text-xs text-[#64758b]">With the switch on, "Attempt archive" opens the blocking modal. With it off, the archive proceeds and a success toast fires — exactly the production flow.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Enforcement Sequence</h3>
    <div class="grid gap-4 md:grid-cols-4">
      <div v-for="(step, i) in exitSteps" :key="i" class="rounded-xl border border-[#e2e8f0] bg-white p-5 shadow-sm">
        <div class="grid h-8 w-8 place-items-center rounded-full bg-[#12607A]/10 text-sm font-bold text-[#12607A]">{{ i + 1 }}</div>
        <p class="mt-3 text-sm font-bold text-[#122033]">{{ step.title }}</p>
        <p class="mt-1 text-xs leading-relaxed text-[#64758b]">{{ step.desc }}</p>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ CSV EXPORT ═══════════════════════ -->
  <section id="csv-export" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">CSV Export</h2>
    <p class="mb-8 text-[#64758b]">Time & Leave exports the currently filtered timesheets and leave requests as one combined CSV via <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5 text-xs">exportToCSV(rows, filename)</code>. The demo below generates and downloads a real file.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Live Export</h3>
    <div class="rounded-xl border border-[#e2e8f0] bg-[#f8fafc] p-8">
      <div class="flex flex-wrap items-center gap-4">
        <button type="button" class="inline-flex h-10 items-center gap-2 rounded-[10px] border border-[#d5dee8] bg-white px-4 text-[13px] font-semibold text-[#475569] shadow-sm transition-colors hover:bg-[#f2f6fa]" @click="exportSampleCSV">
          <Download class="h-4 w-4" /> Download sample CSV
        </button>
        <div class="flex items-center gap-2">
          <code class="rounded-md border border-[#d5dee8] bg-white px-2 py-1 font-mono text-xs text-[#16202e]">geco_time_leave_report_2026-12-11.csv</code>
          <button type="button" aria-label="Copy filename convention" class="grid h-8 w-8 place-items-center rounded-md border border-[#d5dee8] bg-white text-[#64758b] transition-colors hover:bg-[#f2f6fa]" @click="copyFilename">
            <Copy class="h-3.5 w-3.5" />
          </button>
        </div>
      </div>
      <p class="mt-3 text-xs text-[#64758b]">Filename convention: <code class="rounded bg-white px-1.5 py-0.5 text-xs">geco_time_leave_report_YYYY-MM-DD</code>. Export always respects active filters; an empty result shows a toast instead of downloading.</p>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Column Schema</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Column</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Source</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Notes</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3 font-mono text-xs">RecordType</td><td class="px-5 py-3 text-xs">"Timesheet" | "Leave Request"</td><td class="px-5 py-3 text-xs">Discriminator for the combined file</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">Consultant</td><td class="px-5 py-3 text-xs">consultants.full_name</td><td class="px-5 py-3 text-xs">Resolved name, not ID</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">PeriodStart / PeriodEnd</td><td class="px-5 py-3 text-xs">period_* or start/end_date</td><td class="px-5 py-3 text-xs">ISO YYYY-MM-DD</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">TotalHours</td><td class="px-5 py-3 text-xs">timesheets.total_hours</td><td class="px-5 py-3 text-xs">Timesheet rows only</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">LeaveType</td><td class="px-5 py-3 text-xs">leave_requests.leave_type</td><td class="px-5 py-3 text-xs">Underscores replaced with spaces</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">Status / Reason</td><td class="px-5 py-3 text-xs">status label · reason</td><td class="px-5 py-3 text-xs">Human-readable labels</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ═══════════════════════ ACCESSIBILITY ═══════════════════════ -->
  <section id="accessibility" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Accessibility</h2>
    <p class="mb-8 text-[#64758b]">WCAG 2.1 AA is the baseline. Contrast, keyboard operability, and screen-reader semantics are part of every component's definition of done.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Contrast Ratios (measured against white)</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Pair</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Ratio</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Verdict</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr v-for="c in contrastRows" :key="c.pair">
            <td class="px-5 py-3"><span class="mr-2 inline-block h-3 w-3 rounded-full align-middle" :style="{ backgroundColor: c.swatch }"></span>{{ c.pair }}</td>
            <td class="px-5 py-3 font-mono text-xs">{{ c.ratio }}</td>
            <td class="px-5 py-3 text-xs" :class="c.pass ? 'text-[#177245]' : 'text-[#8F5E12]'">{{ c.verdict }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Keyboard Map</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3"><kbd class="rounded border border-[#d5dee8] bg-[#f8fafc] px-2 py-0.5 font-mono text-xs">Esc</kbd></td><td class="px-5 py-3 text-xs">Closes modals, comboboxes, and dropdown menus</td></tr>
          <tr><td class="px-5 py-3"><kbd class="rounded border border-[#d5dee8] bg-[#f8fafc] px-2 py-0.5 font-mono text-xs">Tab</kbd></td><td class="px-5 py-3 text-xs">Natural order; first field auto-focused when a modal opens</td></tr>
          <tr><td class="px-5 py-3"><kbd class="rounded border border-[#d5dee8] bg-[#f8fafc] px-2 py-0.5 font-mono text-xs">Enter</kbd></td><td class="px-5 py-3 text-xs">Selects the highlighted combobox option; activates buttons</td></tr>
          <tr><td class="px-5 py-3"><kbd class="rounded border border-[#d5dee8] bg-[#f8fafc] px-2 py-0.5 font-mono text-xs">↓</kbd></td><td class="px-5 py-3 text-xs">Opens combobox lists</td></tr>
          <tr><td class="px-5 py-3"><kbd class="rounded border border-[#d5dee8] bg-[#f8fafc] px-2 py-0.5 font-mono text-xs">Space</kbd></td><td class="px-5 py-3 text-xs">Toggles switches and checkboxes</td></tr>
        </tbody>
      </table>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">ARIA Inventory</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-xl border border-[#177245]/20 bg-[#177245]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#177245]">✓ Required on every build</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">role="switch"</code> + <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-checked</code> on toggles</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-expanded</code> on accordions, menus, comboboxes</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-current="page"</code> on active nav and pagination</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">role="status" aria-live="polite"</code> on toasts and undo bands</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">role="dialog" aria-modal aria-labelledby</code> on modals</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-label</code> on every icon-only button</li>
          <li>• <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-invalid</code> + <code class="rounded bg-white px-1.5 py-0.5 text-xs">aria-describedby</code> on errored inputs</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#12607A]/20 bg-[#12607A]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#12607A]">Motion & touch</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• Wrap all keyframe animation in a <code class="rounded bg-white px-1.5 py-0.5 text-xs">prefers-reduced-motion</code> kill-switch (see Login.vue)</li>
          <li>• Pointer parallax runs for mouse only and disables under reduced motion</li>
          <li>• Keep interactive targets ≥36px; prefer 44px on touch surfaces</li>
          <li>• Announce async results via sr-only live regions, not just color</li>
          <li>• Never trap focus outside a modal; restore focus on close</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ DATA CONVENTIONS ═══════════════════════ -->
  <section id="conventions" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Data Conventions</h2>
    <p class="mb-8 text-[#64758b]">Shared naming, status, and storage rules that keep every module interoperable.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Reference & Tag Formats</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Offboarding ref</td><td class="px-5 py-3 font-mono text-xs">OB-YYMM{seq}</td><td class="px-5 py-3 font-mono text-xs text-[#8A9BB0]">OB-26121</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Onboarding ref</td><td class="px-5 py-3 font-mono text-xs">ON-YYMM{seq}</td><td class="px-5 py-3 font-mono text-xs text-[#8A9BB0]">ON-26121</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Asset tag</td><td class="px-5 py-3 font-mono text-xs">GECO-{prefix}-{4-digit}</td><td class="px-5 py-3 font-mono text-xs text-[#8A9BB0]">GECO-LT-1042</td></tr>
          <tr><td class="px-5 py-3 font-medium text-[#122033]">Tag prefixes</td><td class="px-5 py-3 font-mono text-xs" colspan="2">LT laptop · MN monitor · PH phone · AC access_card · PR peripheral · OT other</td></tr>
        </tbody>
      </table>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Status Enums</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Consultant lifecycle</p>
        <p class="font-mono text-xs leading-relaxed text-[#64758b]">prospect → active ⇄ on_bench<br/>offboarding → offboarded (lifecycle-locked)</p>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Record lifecycle</p>
        <p class="font-mono text-xs leading-relaxed text-[#64758b]">draft → sent → in_progress → completed → archived<br/>Portal drives in_progress/completed; HR sends & archives</p>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Task states</p>
        <p class="font-mono text-xs leading-relaxed text-[#64758b]">pending · completed · disabled<br/>Config templates use is_disabled boolean instead</p>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Approvals</p>
        <p class="font-mono text-xs leading-relaxed text-[#64758b]">draft · submitted · approved · rejected · cancelled<br/>Approved items can be reverted with a canned reason</p>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Storage Paths (single bucket: config-files)</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Prefix</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Owner</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Used by</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3 font-mono text-xs">config-files/{scope}/</td><td class="px-5 py-3 text-xs">HR</td><td class="px-5 py-3 text-xs">Configuration templates & record-editor uploads</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">offboarding/{subId}/</td><td class="px-5 py-3 text-xs">Consultant</td><td class="px-5 py-3 text-xs">Portal "My uploads" on offboarding tasks</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">onboarding/{subId}/</td><td class="px-5 py-3 text-xs">Consultant</td><td class="px-5 py-3 text-xs">Portal "My uploads" on onboarding tasks</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">consultants/{id}/</td><td class="px-5 py-3 text-xs">HR</td><td class="px-5 py-3 text-xs">Document vault</td></tr>
        </tbody>
      </table>
    </div>
    <p class="mt-3 text-xs text-[#64758b]">The path prefix is the ownership marker: the portal splits "Resources from HR" vs "My uploads" by prefix. All files open through 60-second signed URLs.</p>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Timestamps, Automation & Audit</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Stamps</p>
        <ul class="space-y-1.5 text-xs leading-relaxed text-[#64758b]">
          <li>• ISO 8601 UTC for all *_at timestamps; date-only for LWD, Day One, bench_since</li>
          <li>• Paired actor stamps: completed_at/by · sent_at/by · revoked_at/by · approved_at/by</li>
          <li>• bench_since set on Move to Bench, cleared on Mark Active</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Automation (auto_source)</p>
        <ul class="space-y-1.5 text-xs leading-relaxed text-[#64758b]">
          <li>• <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5">assets:returned_all</code> — all assigned assets returned</li>
          <li>• <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5">accounts:revoked_all</code> — all system accounts revoked</li>
          <li>• NULL = manual. Rules ride the snapshot into offboarding records and auto-complete on asset/account events</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Audit naming</p>
        <ul class="space-y-1.5 text-xs leading-relaxed text-[#64758b]">
          <li>• <code class="rounded bg-[#f1f5f9] px-1.5 py-0.5">entity.verb</code> — consultant.created, task.completed, offboarding.archived, timesheet.approved</li>
          <li>• Meta carries context: from/to, via, portal: 'consultant', ob_ref</li>
          <li>• Every mutation logs via logActivity()</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#e2e8f0] bg-white p-5">
        <p class="mb-2 text-sm font-bold text-[#122033]">Record integrity</p>
        <ul class="space-y-1.5 text-xs leading-relaxed text-[#64758b]">
          <li>• Templates snapshot on create; config edits never mutate live records</li>
          <li>• One active record per consultant per flow (draft/sent/in_progress)</li>
          <li>• Deletes: 3s undo window, storage GC deferred until commit</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════ CONTRIBUTION GUIDE ═══════════════════════ -->
  <section id="governance" class="mb-20 scroll-mt-8">
    <h2 class="mb-2 text-3xl font-bold tracking-tight text-[#122033]">Contribution Guide</h2>
    <p class="mb-8 text-[#64758b]">How to extend the system without fragmenting it. Reuse before you invent.</p>

    <h3 class="mb-4 mt-8 text-lg font-bold text-[#122033]">Adding a Component</h3>
    <div class="grid gap-4 md:grid-cols-5">
      <div v-for="(step, i) in contributeSteps" :key="i" class="rounded-xl border border-[#e2e8f0] bg-white p-5 shadow-sm">
        <div class="grid h-8 w-8 place-items-center rounded-full bg-[#12607A]/10 text-sm font-bold text-[#12607A]">{{ i + 1 }}</div>
        <p class="mt-3 text-sm font-bold text-[#122033]">{{ step.title }}</p>
        <p class="mt-1 text-xs leading-relaxed text-[#64758b]">{{ step.desc }}</p>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Review Checklist</h3>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-xl border border-[#177245]/20 bg-[#177245]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#177245]">✓ Before merge</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• Uses documented tokens — no new hex values</li>
          <li>• Reuses the modal shell, field style, and pill helpers</li>
          <li>• Passes the ARIA inventory and keyboard map</li>
          <li>• Has empty, loading, and error states</li>
          <li>• Logs mutations via logActivity()</li>
          <li>• Documented on this page with a live example</li>
        </ul>
      </div>
      <div class="rounded-xl border border-[#C24152]/20 bg-[#C24152]/5 p-5">
        <p class="mb-2 text-sm font-bold text-[#C24152]">✗ Never</p>
        <ul class="space-y-2 text-sm text-[#475569]">
          <li>• Hardcode colors outside the palette</li>
          <li>• Mutate live records from config edits</li>
          <li>• Ship dynamic Tailwind class names (JIT can't compile them)</li>
          <li>• Delete storage objects before the undo window closes</li>
          <li>• Add a second source of truth for derived status</li>
        </ul>
      </div>
    </div>

    <h3 class="mb-4 mt-10 text-lg font-bold text-[#122033]">Changelog</h3>
    <div class="overflow-hidden rounded-xl border border-[#e2e8f0] bg-white">
      <table class="w-full text-left text-sm">
        <thead><tr class="border-b border-[#e2e8f0] bg-[#F7FAFC]">
          <th class="px-5 py-3 font-semibold text-[#122033]">Version</th>
          <th class="px-5 py-3 font-semibold text-[#122033]">Scope</th>
        </tr></thead>
        <tbody class="divide-y divide-[#f1f5f9] text-[#475569]">
          <tr><td class="px-5 py-3 font-mono text-xs">v1.0 · Phase 5</td><td class="px-5 py-3 text-xs">Analytics widgets, Action Center, full documentation</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">v0.9 · Phase 4</td><td class="px-5 py-3 text-xs">Timesheets & leave, exit-criteria validator, CSV export</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">v0.8 · Phase 3</td><td class="px-5 py-3 text-xs">Assets & access, auto_source automation rules</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">v0.7 · Phase 2</td><td class="px-5 py-3 text-xs">Config filters, active toggles, onboarding templates</td></tr>
          <tr><td class="px-5 py-3 font-mono text-xs">v0.5 · Phase 1</td><td class="px-5 py-3 text-xs">Consultants, offboarding core, lifecycle engine</td></tr>
        </tbody>
      </table>
    </div>

    <div class="mt-10 flex items-center gap-3 border-t border-[#e2e8f0] pt-8">
      <div class="grid h-9 w-9 place-items-center rounded-xl bg-[#12607A] text-white"><BriefcaseBusiness class="h-5 w-5" /></div>
      <p class="text-sm text-[#8A9BB0]">GECO Design v1.0 · Maintained by the HR Workforce product team · Questions → HR Ops</p>
    </div>
  </section>

</article>

<!-- ═══════════════════════ DEMO MODAL ═══════════════════════ -->
<Teleport to="body">
  <div v-if="modalDemoOpen" class="fixed inset-0 z-50 grid place-items-center bg-[rgba(18,32,51,.45)] p-6 backdrop-blur-[3px]" @click.self="modalDemoOpen = false">
    <div role="dialog" aria-modal="true" aria-labelledby="sg-modal-title" class="relative flex max-h-[calc(100dvh-48px)] w-full max-w-[520px] flex-col overflow-hidden rounded-[24px] border border-[#d5dee8] bg-white shadow-lg">
      <button type="button" aria-label="Close dialog" class="absolute right-[14px] top-[14px] z-10 grid h-7 w-7 place-items-center rounded-full border border-[#d5dee8] bg-white text-[#16202e] transition-colors hover:bg-[#f2f6fa]" @click="modalDemoOpen = false">
        <X class="h-3.5 w-3.5" />
      </button>
      <div class="min-h-0 flex-1 overflow-y-auto px-[26px] py-6">
        <h3 id="sg-modal-title" class="mb-5 text-[18px] font-medium text-[#16202e]">Document details</h3>
        <label class="mb-4 block">
          <span :class="labelCls">Document type</span>
          <select :class="inputCls">
            <option>Contract</option><option>Visa</option><option>NDA</option><option>Other</option>
          </select>
        </label>
        <div class="mb-4 grid grid-cols-2 gap-4">
          <label class="block"><span :class="labelCls">Issued</span><input type="date" :class="inputCls" /></label>
          <label class="block"><span :class="labelCls">Expires</span><input type="date" :class="inputCls" /></label>
        </div>
        <label class="block">
          <span :class="labelCls">Notes</span>
          <textarea rows="3" :class="inputCls + ' h-auto resize-y py-[11px]'" placeholder="Optional context…"></textarea>
        </label>
      </div>
      <div class="flex justify-end gap-3 border-t border-[#e2e8f0] px-[26px] py-4">
        <button type="button" class="rounded-[10px] border border-[#d5dee8] bg-white px-[18px] py-[11px] text-sm font-semibold text-[#16202e] hover:bg-[#f2f6fa]" @click="modalDemoOpen = false">Cancel</button>
        <button type="button" class="inline-flex items-center gap-2 rounded-[10px] bg-[#12607A] px-[18px] py-[11px] text-sm font-semibold text-white hover:bg-[#0E4C63]" @click="modalDemoOpen = false; showToast('Document details saved.')">
          <Check class="h-4 w-4" /> Save
        </button>
      </div>
    </div>
  </div>
</Teleport>

<!-- ═══════════════════════ BLOCKER MODAL ═══════════════════════ -->
<Teleport to="body">
  <div v-if="blockerOpen" class="fixed inset-0 z-50 grid place-items-center bg-[rgba(18,32,51,.45)] p-6 backdrop-blur-[3px]" @click.self="blockerOpen = false">
    <div role="dialog" aria-modal="true" aria-labelledby="sg-blocker-title" class="w-full max-w-[460px] rounded-[24px] border border-[#d5dee8] bg-white p-[26px] shadow-lg">
      <h3 id="sg-blocker-title" class="mb-2 text-[18px] font-medium text-[#16202e]">Cannot Complete Offboarding</h3>
      <p class="mb-5 text-[13px] text-[#64758b]">There are unapproved timesheets ending on or before the Last Working Day. Approve them in Time & Leave before archiving this record.</p>
      <div class="flex justify-end gap-3">
        <button type="button" class="rounded-[10px] border border-[#d5dee8] bg-white px-[18px] py-[11px] text-sm font-semibold text-[#16202e] hover:bg-[#f2f6fa]" @click="blockerOpen = false">Close</button>
        <button type="button" class="rounded-[10px] bg-[#12607A] px-[18px] py-[11px] text-sm font-semibold text-white hover:bg-[#0E4C63]" @click="blockerOpen = false; showToast('Opening Time & Leave…')">Go to Time & Leave</button>
      </div>
    </div>
  </div>
</Teleport>

<!-- ═══════════════════════ TOAST ═══════════════════════ -->
<div v-if="toast" role="status" aria-live="polite" class="fixed bottom-6 right-6 z-[60] rounded-[10px] bg-[#16202e] px-4 py-3 text-sm font-medium text-white shadow-lg">
  {{ toast }}
</div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onBeforeUnmount } from 'vue'
import {
  BriefcaseBusiness, Check, User, X, ArrowRight, Edit, Trash2, Download,
  Clock, Calendar, ShieldCheck, Bell, Search, ChevronDown, ChevronLeft, ChevronRight,
  AlertCircle, AlertTriangle, Info, CheckCircle, Mail, Upload, FileText, Inbox,
  Undo2, Plus, Users, UserPlus, UserMinus, CheckCheck, CalendarClock, Package,
  ExternalLink, Copy, SlidersHorizontal, TrendingUp,
} from 'lucide-vue-next'

/* ── Shared demo class strings (house field style) ── */
const inputCls = 'h-11 w-full rounded-[10px] border border-[#d5dee8] bg-white px-[14px] text-sm text-[#16202e] transition-[border-color,box-shadow] duration-150 placeholder:text-[#8a97a8] hover:border-[#b9c8d8] focus:border-[#12607A] focus:outline-none focus:ring-[3px] focus:ring-[rgba(18,96,142,.18)]'
const labelCls = 'mb-2 block text-xs font-medium tracking-[.2px] text-[#64758b]'

/* ── Foundations data ── */
const brandColors = [
  { name: 'Brand Teal', hex: '#12607A', usage: 'Primary actions, links, active states' },
  { name: 'Deep Navy', hex: '#122033', usage: 'Backgrounds, headings, dark mode base' },
  { name: 'Ink', hex: '#16202e', usage: 'Body text, high contrast elements' },
  { name: 'Muted Slate', hex: '#8A9BB0', usage: 'Secondary text, metadata, placeholders' },
]
const statusColors = [
  { name: 'Success', hex: '#177245', usage: 'Completed, approved, positive states' },
  { name: 'Warning', hex: '#B0761A', usage: 'Pending, submitted, needs attention' },
  { name: 'Danger', hex: '#C24152', usage: 'Errors, rejected, destructive actions' },
  { name: 'Info', hex: '#0284c7', usage: 'Informational messages, help text' },
]
const opacities = [
  { label: '5%', value: '5' }, { label: '10%', value: '10' }, { label: '20%', value: '20' },
  { label: '30%', value: '30' }, { label: '50%', value: '50' }, { label: '70%', value: '70' },
]
const spacingScale = [
  { label: 'p-2', width: '8px', value: '8px' }, { label: 'p-3', width: '12px', value: '12px' },
  { label: 'p-4', width: '16px', value: '16px' }, { label: 'p-6', width: '24px', value: '24px' },
  { label: 'p-8', width: '32px', value: '32px' }, { label: 'p-12', width: '48px', value: '48px' },
]

/* ── Toast ── */
const toast = ref('')
let toastTimer: number | undefined
function showToast(msg: string) {
  toast.value = msg
  window.clearTimeout(toastTimer)
  toastTimer = window.setTimeout(() => { toast.value = '' }, 3000)
}

/* ── Forms demos ── */
const emailDemo = ref('')
const emailDemoTouched = ref(false)
const emailDemoError = computed(() => {
  if (!emailDemoTouched.value) return ''
  if (!emailDemo.value.trim()) return 'Email is required.'
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailDemo.value.trim())) return 'Enter a valid email address.'
  return ''
})
const searchDemo = ref('')
const checkboxDemo = ref(true)
const switchDemo = ref(true)
const fileDemoInput = ref<HTMLInputElement | null>(null)
function onFileDemoPicked(e: Event) {
  const input = e.target as HTMLInputElement
  if (input.files?.length) showToast(`Selected ${input.files.length} file(s) — demo only, not uploaded.`)
  input.value = ''
}
function onFileDemoDrop(e: DragEvent) {
  if (e.dataTransfer?.files?.length) showToast(`Dropped ${e.dataTransfer.files.length} file(s) — demo only, not uploaded.`)
}

/* Combobox demo */
const comboOptions = [
  { id: '', name: 'All consultants (full catalog)' },
  { id: 'c1', name: 'Kyay Mon — Senior Business Analyst' },
  { id: 'c2', name: 'Daniel Ong — Solutions Architect' },
  { id: 'c3', name: 'Angela Reyes — Payroll Specialist' },
  { id: 'c4', name: 'Priya Nair — HR Operations Lead' },
]
const comboOpen = ref(false)
const comboEditing = ref(false)
const comboSelected = ref('')
const comboText = ref('All consultants (full catalog)')
const comboSelectedLabel = computed(() => comboOptions.find(o => o.id === comboSelected.value)?.name ?? 'All consultants (full catalog)')
const filteredComboOptions = computed(() => {
  if (!comboEditing.value) return comboOptions
  const q = comboText.value.trim().toLowerCase()
  if (!q) return comboOptions
  return comboOptions.filter(o => o.name.toLowerCase().includes(q))
})
function onComboInput(e: Event) {
  comboText.value = (e.target as HTMLInputElement).value
  comboEditing.value = true
  comboOpen.value = true
}
function selectCombo(opt: { id: string; name: string }) {
  comboSelected.value = opt.id
  comboText.value = opt.name
  comboEditing.value = false
  comboOpen.value = false
}
function closeCombo() {
  const text = comboText.value.trim().toLowerCase()
  const exact = comboOptions.find(o => o.name.toLowerCase() === text)
  if (exact) { comboSelected.value = exact.id; comboText.value = exact.name }
  else { comboText.value = comboSelectedLabel.value }
  comboEditing.value = false
  comboOpen.value = false
}

/* ── Badges data ── */
const recordPills = [
  { key: 'draft', label: 'Draft', cls: 'border border-[#A9C4DC] bg-[#E4EEF6] text-[#16202e]' },
  { key: 'sent', label: 'Pending', cls: 'bg-[#B0761A] text-white' },
  { key: 'in_progress', label: 'In Progress', cls: 'bg-[#0E5A8C] text-white' },
  { key: 'completed', label: 'Completed', cls: 'bg-[#177245] text-white' },
  { key: 'archived', label: 'Archived', cls: 'bg-[#e5eaf1] text-[#7b8794]' },
]
const consultantPills = [
  { key: 'prospect', label: 'Prospect', cls: 'border border-[#A9C4DC] bg-[#E4EEF6] text-[#16202e]' },
  { key: 'active', label: 'Active', cls: 'bg-[#177245] text-white' },
  { key: 'on_bench', label: 'On Bench', cls: 'bg-[#B0761A] text-white' },
  { key: 'offboarding', label: 'Offboarding', cls: 'bg-[#0E5A8C] text-white' },
  { key: 'offboarded', label: 'Offboarded', cls: 'bg-[#e5eaf1] text-[#7b8794]' },
]
const miscPills = [
  { key: 'submitted', label: 'Submitted', cls: 'bg-[#B0761A] text-white' },
  { key: 'approved', label: 'Approved', cls: 'bg-[#177245] text-white' },
  { key: 'rejected', label: 'Rejected', cls: 'bg-[#C24152] text-white' },
  { key: 'cancelled', label: 'Cancelled', cls: 'bg-[#e5eaf1] text-[#7b8794]' },
  { key: 'assigned', label: 'Assigned', cls: 'bg-[#0E5A8C] text-white' },
  { key: 'in_stock', label: 'In Stock', cls: 'border border-[#A9C4DC] bg-[#E4EEF6] text-[#16202e]' },
  { key: 'maintenance', label: 'Maintenance', cls: 'bg-[#B0761A] text-white' },
  { key: 'retired', label: 'Retired', cls: 'bg-[#e5eaf1] text-[#7b8794]' },
  { key: 'account active', label: 'Active', cls: 'bg-[#B0761A] text-white' },
  { key: 'revoked', label: 'Revoked', cls: 'bg-[#e5eaf1] text-[#7b8794]' },
]

/* ── Tables & lists demos ── */
const tableDemo = [
  { name: 'Kyay Mon', email: 'kyay.mon@geco.asia', client: 'GECO Asia / Payroll Transformation', status: 'Active', pill: 'bg-[#177245] text-white' },
  { name: 'Daniel Ong', email: 'daniel.ong@geco.asia', client: 'P&G Digital Ops', status: 'On Bench', pill: 'bg-[#B0761A] text-white' },
  { name: 'Angela Reyes', email: 'angela.reyes@geco.asia', client: 'Shopee Regional', status: 'Offboarding', pill: 'bg-[#0E5A8C] text-white' },
]
const listSeed = [
  { id: 1, name: 'Employment_Contract.pdf', meta: 'PDF · 240 KB', icon: FileText },
  { id: 2, name: 'GECO-LT-1042 · ThinkPad T14', meta: 'Laptop · Assigned', icon: Package },
]
const listDemo = ref([...listSeed])
function removeListItem(id: number) { listDemo.value = listDemo.value.filter(f => f.id !== id) }
function resetListDemo() { listDemo.value = [...listSeed] }

/* ── Cards demos ── */
const metricDemo = [
  { title: 'Total Consultants', value: 300, icon: Users, chip: 'bg-[#12607A]/10 text-[#12607A]' },
  { title: 'Completed This Month', value: 12, icon: CheckCircle, chip: 'bg-[#177245]/10 text-[#177245]' },
  { title: 'Pending Approvals', value: 8, icon: Clock, chip: 'bg-[#B0761A]/10 text-[#B0761A]' },
  { title: 'Avg Cycle Time', value: '14 d', icon: TrendingUp, chip: 'bg-[#0284c7]/10 text-[#0284c7]' },
]
const tabsDemoItems = [
  { key: 'docs', label: 'Documents' },
  { key: 'records', label: 'Offboarding Records' },
] as const
const tabsDemo = ref<'docs' | 'records'>('docs')

/* ── Checklist demo (live) ── */
let taskSeq = 3
const checklistTasks = ref([
  { id: 1, title: 'Final Timesheet Approval', status: 'pending', instructions: 'Ensure every timesheet up to the last working day is submitted and approved.', url: 'https://hr.geco.asia/time-leave' },
  { id: 2, title: 'Expense Reconciliation', status: 'completed', instructions: '', url: '' },
  { id: 3, title: 'Client Sign-off Letter', status: 'pending', instructions: '', url: '' },
  { id: 4, title: 'Legacy VPN Cleanup', status: 'disabled', instructions: '', url: '' },
])
const checklistExpanded = ref(true)
const checklistActive = computed(() => checklistTasks.value.filter(t => t.status !== 'disabled').length)
const checklistDone = computed(() => checklistTasks.value.filter(t => t.status === 'completed').length)
const checklistPercent = computed(() => checklistActive.value === 0 ? 0 : Math.round((checklistDone.value / checklistActive.value) * 100))
const checklistGroupPill = computed(() => {
  if (checklistActive.value > 0 && checklistDone.value === checklistActive.value) return { label: 'Completed', cls: 'bg-[#177245] text-white' }
  if (checklistDone.value > 0) return { label: 'In Progress', cls: 'bg-[#0E5A8C] text-white' }
  return { label: 'Pending', cls: 'bg-[#B0761A] text-white' }
})
function taskPill(status: string) {
  if (status === 'completed') return { label: 'Completed', cls: 'bg-[#177245] text-white' }
  if (status === 'disabled') return { label: 'Disabled', cls: 'bg-[#e5eaf1] text-[#7b8794]' }
  return { label: 'Pending', cls: 'bg-[#B0761A] text-white' }
}
function addDemoTask() {
  taskSeq += 1
  checklistTasks.value.push({ id: taskSeq, title: `New task ${taskSeq - 3}`, status: 'pending', instructions: '', url: '' })
  showToast('Task added to the group.')
}

/* ── Modals ── */
const modalDemoOpen = ref(false)
const blockerOpen = ref(false)
const inlineConfirm = ref(false)
function onEsc(e: KeyboardEvent) {
  if (e.key === 'Escape') { modalDemoOpen.value = false; blockerOpen.value = false }
}
watch([modalDemoOpen, blockerOpen], ([m, b]) => {
  const open = m || b
  document.body.style.overflow = open ? 'hidden' : ''
  if (open) window.addEventListener('keydown', onEsc)
  else window.removeEventListener('keydown', onEsc)
})

/* ── Undo demo ── */
const undoItemVisible = ref(true)
const undoActive = ref(false)
const undoSeconds = ref(3)
let undoTimer: number | undefined
let undoTick: number | undefined
function undoDelete() {
  undoItemVisible.value = false
  undoActive.value = true
  undoSeconds.value = 3
  window.clearInterval(undoTick)
  undoTick = window.setInterval(() => { undoSeconds.value = Math.max(0, undoSeconds.value - 1) }, 1000)
  window.clearTimeout(undoTimer)
  undoTimer = window.setTimeout(() => { undoActive.value = false; window.clearInterval(undoTick) }, 3000)
}
function undoRestore() {
  window.clearTimeout(undoTimer)
  window.clearInterval(undoTick)
  undoActive.value = false
  undoItemVisible.value = true
  showToast('Item restored with original ID.')
}

/* ── Progress demo ── */
const progressDemo = ref(68)

/* ── Pagination demo (house windowing algorithm) ── */
const DEMO_TOTAL = 95
const DEMO_PAGE_SIZE = 10
const demoPage = ref(1)
const demoTotalPages = computed(() => Math.ceil(DEMO_TOTAL / DEMO_PAGE_SIZE))
const pageRangeStart = computed(() => (demoPage.value - 1) * DEMO_PAGE_SIZE + 1)
const pageRangeEnd = computed(() => Math.min(DEMO_TOTAL, demoPage.value * DEMO_PAGE_SIZE))
const demoPageButtons = computed<(number | '…')[]>(() => {
  const total = demoTotalPages.value
  const current = demoPage.value
  if (total <= 7) return Array.from({ length: total }, (_, i) => i + 1)
  const pages: (number | '…')[] = [1]
  if (current > 3) pages.push('…')
  for (let p = Math.max(2, current - 1); p <= Math.min(total - 1, current + 1); p++) pages.push(p)
  if (current < total - 2) pages.push('…')
  pages.push(total)
  return pages
})

/* ── Notifications demo ── */
const notifSeed = [
  { id: 1, actor: 'Mika Santos', message: 'approved a timesheet.', time: '12m ago', icon: CheckCheck, bg: 'bg-[#177245]/10', color: 'text-[#177245]' },
  { id: 2, actor: 'Ramon Cruz', message: 'rejected a leave request.', time: '1h ago', icon: UserMinus, bg: 'bg-[#C24152]/10', color: 'text-[#C24152]' },
  { id: 3, actor: 'Tricia Almodiente', message: 'created a new offboarding.', time: '3h ago', icon: UserPlus, bg: 'bg-[#12607A]/10', color: 'text-[#12607A]' },
]
const notifItems = ref([...notifSeed])
const notifOpen = ref(false)
function resetNotifDemo() { notifItems.value = [...notifSeed] }

/* ── Exit criteria demo ── */
const exitBlocked = ref(true)
function attemptArchive() {
  if (exitBlocked.value) { blockerOpen.value = true; return }
  showToast('Record archived — no exit-criteria blockers.')
}
const exitSteps = [
  { title: 'Check', desc: 'On profile load, query unapproved timesheets ending ≤ LWD.' },
  { title: 'Warn', desc: 'Show the red warning card inline while blockers exist.' },
  { title: 'Block', desc: 'Archive attempts open the blocking modal with a deep link.' },
  { title: 'Resolve', desc: 'Approve in Time & Leave, then archive proceeds normally.' },
]

/* ── CSV export demo (real download) ── */
function exportSampleCSV() {
  const rows = [
    { RecordType: 'Timesheet', Consultant: 'Kyay Mon', PeriodStart: '2026-11-23', PeriodEnd: '2026-12-06', TotalHours: 80, Status: 'Approved' },
    { RecordType: 'Timesheet', Consultant: 'Daniel Ong', PeriodStart: '2026-12-07', PeriodEnd: '2026-12-20', TotalHours: 40, Status: 'Submitted' },
    { RecordType: 'Leave Request', Consultant: 'Angela Reyes', PeriodStart: '2026-12-14', PeriodEnd: '2026-12-16', LeaveType: 'Sick leave', Status: 'Approved', Reason: 'Medical' },
    { RecordType: 'Leave Request', Consultant: 'Kyay Mon', PeriodStart: '2026-12-08', PeriodEnd: '2026-12-12', LeaveType: 'Vacation', Status: 'Rejected', Reason: 'Peak billing period' },
  ]
  const headers = [...new Set(rows.flatMap(r => Object.keys(r)))]
  const esc = (v: unknown) => `"${String(v ?? '').replace(/"/g, '""')}"`
  const csv = [headers.join(','), ...rows.map(r => headers.map(h => esc((r as Record<string, unknown>)[h])).join(','))].join('\n')
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'geco_time_leave_report_2026-12-11.csv'
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
  URL.revokeObjectURL(url)
  showToast('CSV exported successfully!')
}
async function copyFilename() {
  const name = 'geco_time_leave_report_YYYY-MM-DD'
  try { await navigator.clipboard.writeText(name) } catch { /* clipboard unavailable */ }
  showToast('Filename convention copied.')
}

/* ── Accessibility data ── */
const contrastRows = [
  { pair: 'Navy #122033 on white', swatch: '#122033', ratio: '≈16.1:1', verdict: 'AAA — all text', pass: true },
  { pair: 'White on teal #12607A', swatch: '#12607A', ratio: '≈7.0:1', verdict: 'AAA — all text', pass: true },
  { pair: 'White on blue #0E5A8C', swatch: '#0E5A8C', ratio: '≈7.3:1', verdict: 'AAA — all text', pass: true },
  { pair: 'White on green #177245', swatch: '#177245', ratio: '≈6.0:1', verdict: 'AA — all text', pass: true },
  { pair: 'White on red #C24152', swatch: '#C24152', ratio: '≈5.0:1', verdict: 'AA — all text', pass: true },
  { pair: 'Slate #64758b on white', swatch: '#64758b', ratio: '≈4.7:1', verdict: 'AA — small text OK', pass: true },
  { pair: 'White on amber #B0761A', swatch: '#B0761A', ratio: '≈3.9:1', verdict: 'Bold pill labels only; use #8F5E12 for small text', pass: false },
  { pair: 'Muted #8A9BB0 on white', swatch: '#8A9BB0', ratio: '≈2.8:1', verdict: 'Decorative/large only — never essential small text', pass: false },
]

/* ── Contribution data ── */
const contributeSteps = [
  { title: 'Propose', desc: 'Check this page first — reuse an existing pattern if one fits.' },
  { title: 'Build', desc: 'Use documented tokens, the field style, and the modal shell.' },
  { title: 'Verify', desc: 'Run the ARIA inventory, keyboard map, and all states.' },
  { title: 'Document', desc: 'Add a live example section here with spec tables.' },
  { title: 'Review', desc: 'Design + engineering sign-off against the checklist below.' },
]

/* ── Cleanup ── */
onBeforeUnmount(() => {
  window.clearTimeout(toastTimer)
  window.clearTimeout(undoTimer)
  window.clearInterval(undoTick)
  window.removeEventListener('keydown', onEsc)
  document.body.style.overflow = ''
})
</script>