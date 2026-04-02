<template>
  <main class="p">
    <h1>Pretext Demo</h1>
    <p class="s">预测高度 {{ r.height }}px / {{ r.lineCount }} 行，真实高度 {{ h }}px</p>
    <textarea v-model="t" rows="5"></textarea>
    <label>宽度 {{ w }}<input v-model="w" type="range" min="180" max="520" step="10"></label>
    <label>字号 {{ z }}<input v-model="z" type="range" min="14" max="28"></label>
    <label>行高 {{ lh }}<input v-model="lh" type="range" min="18" max="40"></label>
    <label><input v-model="pre" type="checkbox"> pre-wrap</label>
    <div class="g">
      <section>
        <h2>DOM</h2>
        <div :style="{width:w+'px'}"><div ref="el" class="box" :style="st">{{ t }}</div></div>
      </section>
      <section>
        <h2>Lines</h2>
        <div :style="{width:w+'px'}">
          <div v-for="(x,i) in ls.lines" :key="i" class="l">{{ i+1 }}. {{ x.text }} <em>{{ Math.round(x.width) }}px</em></div>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup>
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { layout, layoutWithLines, prepare, prepareWithSegments } from '@chenglou/pretext'
const t = ref('Pretext 可以在不触发 DOM reflow 的前提下预测文本高度。Mix English 中文 emoji 🚀 and Arabic مرحبا together.')
const w = ref(320), z = ref(18), lh = ref(28), pre = ref(false), el = ref(null), h = ref(0)
const f = computed(() => `${z.value}px Arial,"PingFang SC",sans-serif`)
const o = computed(() => pre.value ? { whiteSpace: 'pre-wrap' } : void 0)
const st = computed(() => ({ font: f.value, lineHeight: `${lh.value}px`, whiteSpace: pre.value ? 'pre-wrap' : 'normal' }))
const p = computed(() => prepare(t.value, f.value, o.value))
const ps = computed(() => prepareWithSegments(t.value, f.value, o.value))
const r = computed(() => layout(p.value, +w.value, +lh.value))
const ls = computed(() => layoutWithLines(ps.value, +w.value, +lh.value))
async function m(){await nextTick();if(document.fonts?.ready)await document.fonts.ready;h.value=Math.round(el.value?.getBoundingClientRect().height||0)}
watch([t,w,z,lh,pre],m,{flush:'post'});onMounted(m)
</script>

<style scoped>
body{margin:0}.p{max-width:1100px;margin:auto;padding:24px;font:14px Arial,sans-serif}.s{color:#666}
textarea,input{width:100%}.g{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:16px}
.box,.l{border:1px solid #ddd;border-radius:10px;background:#fff;padding:12px}.l{margin-bottom:8px}
em{float:right;color:#888}@media (max-width:800px){.g{grid-template-columns:1fr}}
</style>
