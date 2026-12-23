<template>
  <div class="demonstrative-pronouns mx-auto grid w-fit max-w-full gap-x-2">
    <SectionSubheader
      id="pronouns-demonstrative"
      class="m-0 pt-6 pb-1 whitespace-nowrap [grid-area:t1]"
    >
      Вказівні займенники
    </SectionSubheader>
    <SectionSubheader id="pronouns-relative" class="m-0 pt-6 pb-1 whitespace-nowrap [grid-area:t2]">
      Відносні займенники
    </SectionSubheader>

    <template v-for="set in LABEL_SETS" :key="set.pref">
      <div
        v-for="(x, i) in set.cases"
        :key="`${set.pref}${x}`"
        :style="{ gridArea: `${set.pref}${i}` }"
        :class="set.class"
      >
        {{ CASE_SHORTEN_NAME[x]
        }}<template v-if="i === 0">&nbsp;{{ NUMBER_SHORT_NAME[set.number] }}</template>
      </div>
    </template>

    <div class="h-3 [grid-area:ga] min-[30em]:hidden" />
    <div class="h-3 [grid-area:gb] min-[30em]:hidden" />
    <div class="h-4 [grid-area:gap1] lg:hidden" />
    <div class="h-3 [grid-area:gc] min-[30em]:hidden" />
    <div class="h-3 [grid-area:gd] min-[30em]:hidden" />
    <div class="h-3 [grid-area:ge] min-[30em]:hidden" />
    <div class="h-3 [grid-area:gf] min-[30em]:hidden" />

    <Gr class="[grid-area:a0]" text="ὅδε" />
    <Gr class="[grid-area:a1]" text="τοῦδε" />
    <Gr class="[grid-area:a2]" text="τῷδε" />
    <Gr class="[grid-area:a3]" text="τόνδε" />
    <Gr class="[grid-area:a4]" text="οἵδε" />
    <Gr class="[grid-area:a5]" text="τῶνδε" />
    <Gr class="[grid-area:a6]" text="τοῖσδε" />
    <Gr class="[grid-area:a7]" text="τούσδε" />

    <Gr class="[grid-area:b0]" text="ἥδε" />
    <Gr class="[grid-area:b1]" text="τῆσδε" />
    <Gr class="[grid-area:b2]" text="τῇδε" />
    <Gr class="[grid-area:b3]" text="τήνδε" />
    <Gr class="[grid-area:b4]" text="αἵδε" />
    <Gr class="[grid-area:b5]" text="τῶνδε" />
    <Gr class="[grid-area:b6]" text="ταῖσδε" />
    <Gr class="[grid-area:b7]" text="τάσδε" />

    <Gr class="[grid-area:c0]" text="τόδε" />
    <Gr class="[grid-area:c1]" text="τοῦδε" />
    <Gr class="[grid-area:c2]" text="τῷδε" />
    <Gr class="[grid-area:c3]" text="τόδε" />
    <Gr class="[grid-area:c4]" text="τάδε" />
    <Gr class="[grid-area:c5]" text="τῶνδε" />
    <Gr class="[grid-area:c6]" text="τοῖσδε" />
    <Gr class="[grid-area:c7]" text="τάδε" />

    <Gr class="[grid-area:d0]" text="οὗτος" />
    <Gr class="[grid-area:d1]" text="τούτου" />
    <Gr class="[grid-area:d2]" text="τούτῳ" />
    <Gr class="[grid-area:d3]" text="τοῦτον" />
    <Gr class="[grid-area:d4]" text="οὗτοι" />
    <Gr class="[grid-area:d5]" text="τούτων" />
    <Gr class="[grid-area:d6]" text="τούτοις" />
    <Gr class="[grid-area:d7]" text="τούτους" />

    <Gr class="[grid-area:e0]" text="αὕτη" />
    <Gr class="[grid-area:e1]" text="ταύτης" />
    <Gr class="[grid-area:e2]" text="ταύτῃ" />
    <Gr class="[grid-area:e3]" text="ταύτην" />
    <Gr class="[grid-area:e4]" text="αὗται" />
    <Gr class="[grid-area:e5]" text="τούτων" />
    <Gr class="[grid-area:e6]" text="ταύταις" />
    <Gr class="[grid-area:e7]" text="ταύτᾱς" />

    <Gr class="[grid-area:f0]" text="τοῦτο" />
    <Gr class="[grid-area:f1]" text="τούτου" />
    <Gr class="[grid-area:f2]" text="τούτῳ" />
    <Gr class="[grid-area:f3]" text="τοῦτο" />
    <Gr class="[grid-area:f4]" text="ταῦτα" />
    <Gr class="[grid-area:f5]" text="τούτων" />
    <Gr class="[grid-area:f6]" text="τούτοις" />
    <Gr class="[grid-area:f7]" text="ταῦτα" />

    <Gr class="[grid-area:g0]" text="ὅς" />
    <Gr class="[grid-area:g1]" text="οὗ" />
    <Gr class="[grid-area:g2]" text="ᾧ" />
    <Gr class="[grid-area:g3]" text="ὅν" />
    <Gr class="[grid-area:g4]" text="οἵ" />
    <Gr class="[grid-area:g5]" text="ὧν" />
    <Gr class="[grid-area:g6]" text="οἷς" />
    <Gr class="[grid-area:g7]" text="οὕς" />

    <Gr class="[grid-area:i0]" text="ἥ" />
    <Gr class="[grid-area:i1]" text="ἧς" />
    <Gr class="[grid-area:i2]" text="ᾗ" />
    <Gr class="[grid-area:i3]" text="ἥν" />
    <Gr class="[grid-area:i4]" text="αἵ" />
    <Gr class="[grid-area:i5]" text="ὧν" />
    <Gr class="[grid-area:i6]" text="αἷς" />
    <Gr class="[grid-area:i7]" text="ἅς" />

    <Gr class="[grid-area:j0]" text="ὅ" />
    <Gr class="[grid-area:j1]" text="οὗ" />
    <Gr class="[grid-area:j2]" text="ᾧ" />
    <Gr class="[grid-area:j3]" text="ὅ" />
    <Gr class="[grid-area:j4]" text="ἅ" />
    <Gr class="[grid-area:j5]" text="ὧν" />
    <Gr class="[grid-area:j6]" text="οἷς" />
    <Gr class="[grid-area:j7]" text="ἅ" />
  </div>
</template>

<script setup lang="ts">
import Gr from './GreekSpan.vue'
import SectionSubheader from './SectionSubheader.vue'
import { CASE_SHORTEN_NAME, NUMBER_SHORT_NAME } from '@/components/cases.ts'
import type { GreekCase } from '@/data/greekCase.ts'
import type { TNumber } from '@/types'

type LabelSet = {
  pref: string
  number: TNumber
  cases: readonly GreekCase[]
  class: string
}

const CASES = [
  'nominative',
  'genitive',
  'dative',
  'accusative',
] as const satisfies readonly GreekCase[]

const LABEL_SETS: LabelSet[] = [
  { pref: 's', number: 'singular', cases: CASES, class: 'whitespace-nowrap' },
  { pref: 'p', number: 'plural', cases: CASES, class: 'whitespace-nowrap' },
  { pref: 's2', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p2', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 's3', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p3', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 's4', number: 'singular', cases: CASES, class: 'whitespace-nowrap lg:hidden' },
  { pref: 'p4', number: 'plural', cases: CASES, class: 'whitespace-nowrap lg:hidden' },
  { pref: 's5', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p5', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 's6', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p6', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 's7', number: 'singular', cases: CASES, class: 'whitespace-nowrap lg:hidden' },
  { pref: 'p7', number: 'plural', cases: CASES, class: 'whitespace-nowrap lg:hidden' },
  { pref: 's8', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p8', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 's9', number: 'singular', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
  { pref: 'p9', number: 'plural', cases: CASES, class: 'whitespace-nowrap min-[30em]:hidden' },
]
</script>

<style scoped lang="scss">
.demonstrative-pronouns {
  align-items: baseline;
  grid-template:
    't1   t1'
    's0   a0'
    's1   a1'
    's2   a2'
    's3   a3'
    'p0   a4'
    'p1   a5'
    'p2   a6'
    'p3   a7'
    'ga   ga'
    's20  b0'
    's21  b1'
    's22  b2'
    's23  b3'
    'p20  b4'
    'p21  b5'
    'p22  b6'
    'p23  b7'
    'gb   gb'
    's30  c0'
    's31  c1'
    's32  c2'
    's33  c3'
    'p30  c4'
    'p31  c5'
    'p32  c6'
    'p33  c7'
    'gap1 gap1'
    's40  d0'
    's41  d1'
    's42  d2'
    's43  d3'
    'p40  d4'
    'p41  d5'
    'p42  d6'
    'p43  d7'
    'gc   gc'
    's50  e0'
    's51  e1'
    's52  e2'
    's53  e3'
    'p50  e4'
    'p51  e5'
    'p52  e6'
    'p53  e7'
    'gd   gd'
    's60  f0'
    's61  f1'
    's62  f2'
    's63  f3'
    'p60  f4'
    'p61  f5'
    'p62  f6'
    'p63  f7'
    't2   t2'
    's70  g0'
    's71  g1'
    's72  g2'
    's73  g3'
    'p70  g4'
    'p71  g5'
    'p72  g6'
    'p73  g7'
    'ge   ge'
    's80  i0'
    's81  i1'
    's82  i2'
    's83  i3'
    'p80  i4'
    'p81  i5'
    'p82  i6'
    'p83  i7'
    'gf   gf'
    's90  j0'
    's91  j1'
    's92  j2'
    's93  j3'
    'p90  j4'
    'p91  j5'
    'p92  j6'
    'p93  j7';

  @media (width >= 30em) {
    grid-template:
      't1   t1   t1   t1'
      's0   a0   b0   c0'
      's1   a1   b1   c1'
      's2   a2   b2   c2'
      's3   a3   b3   c3'
      'p0   a4   b4   c4'
      'p1   a5   b5   c5'
      'p2   a6   b6   c6'
      'p3   a7   b7   c7'
      'gap1 gap1 gap1 gap1'
      's40  d0   e0   f0'
      's41  d1   e1   f1'
      's42  d2   e2   f2'
      's43  d3   e3   f3'
      'p40  d4   e4   f4'
      'p41  d5   e5   f5'
      'p42  d6   e6   f6'
      'p43  d7   e7   f7'
      't2   t2   t2   t2'
      's70  g0   i0   j0'
      's71  g1   i1   j1'
      's72  g2   i2   j2'
      's73  g3   i3   j3'
      'p70  g4   i4   j4'
      'p71  g5   i5   j5'
      'p72  g6   i6   j6'
      'p73  g7   i7   j7';
  }

  @media (width >= 64rem) {
    grid-template:
      't1  t1  t1  t1  t1  t1  t1  t2  t2  t2'
      's0  a0  b0  c0  d0  e0  f0  g0  i0  j0'
      's1  a1  b1  c1  d1  e1  f1  g1  i1  j1'
      's2  a2  b2  c2  d2  e2  f2  g2  i2  j2'
      's3  a3  b3  c3  d3  e3  f3  g3  i3  j3'
      'p0  a4  b4  c4  d4  e4  f4  g4  i4  j4'
      'p1  a5  b5  c5  d5  e5  f5  g5  i5  j5'
      'p2  a6  b6  c6  d6  e6  f6  g6  i6  j6'
      'p3  a7  b7  c7  d7  e7  f7  g7  i7  j7';
  }
}
</style>
