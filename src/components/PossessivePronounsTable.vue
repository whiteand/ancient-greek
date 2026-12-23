<template>
  <div class="possessive-pronouns">
    <div class="possessive-nonrefl">
      <div class="text-center font-bold whitespace-nowrap [grid-area:n0]">незворотні</div>
      <div class="text-center whitespace-nowrap [grid-area:h1]">неемфатичні</div>
      <div class="text-center whitespace-nowrap [grid-area:h2]">емфатичні</div>

      <div class="whitespace-nowrap [grid-area:a0]">
        <Gr text="ὁ φίλος" />
        {{ ' ' }}
        <Gr :class="ink" text="μου" />
      </div>
      <div class="whitespace-nowrap [grid-area:b0]">
        <Gr text="ὁ" />
        {{ ' ' }}
        <Gr :class="ink" text="ἐμὸς" />
        {{ ' ' }}
        <Gr text="φίλος" />
      </div>

      <div class="whitespace-nowrap [grid-area:a1]">
        <Gr text="ὁ φίλος" />
        {{ ' ' }}
        <Gr :class="ink" text="σου" />
      </div>
      <div class="whitespace-nowrap [grid-area:b1]">
        <Gr text="ὁ" />
        {{ ' ' }}
        <Gr :class="ink" text="σὸς" />
        {{ ' ' }}
        <Gr text="φίλος" />
      </div>

      <Gr class="whitespace-nowrap [grid-area:a2]" text="ὁ φίλος αὐτοῦ,-ῆς" />
      <Gr class="whitespace-nowrap [grid-area:b2]" text="ὁ τούτου φίλος" />

      <div class="whitespace-nowrap [grid-area:a3]">
        <Gr text="ὁ φίλος" />
        {{ ' ' }}
        <Gr :class="ink" text="ἡμῶν" />
      </div>
      <div class="whitespace-nowrap [grid-area:b3]">
        <Gr text="ὁ" />
        {{ ' ' }}
        <Gr :class="ink" text="ἡμέτερος" />
        {{ ' ' }}
        <Gr text="φίλος" />
      </div>

      <div class="whitespace-nowrap [grid-area:a4]">
        <Gr text="ὁ φίλος" />
        {{ ' ' }}
        <Gr :class="ink" text="ὑμῶν" />
      </div>
      <div class="whitespace-nowrap [grid-area:b4]">
        <Gr text="ὁ" />
        {{ ' ' }}
        <Gr :class="ink" text="ὑμέτερος" />
        {{ ' ' }}
        <Gr text="φίλος" />
      </div>

      <Gr class="whitespace-nowrap [grid-area:a5]" text="ὁ φίλος αὐτῶν" />
      <Gr class="whitespace-nowrap [grid-area:b5]" text="ὁ τούτων φίλος" />
    </div>

    <div class="possessive-refl">
      <div class="text-center font-bold whitespace-nowrap [grid-area:r0]">зворотні</div>
      <div class="text-center whitespace-nowrap [grid-area:h3]">неемфатичні</div>
      <div class="text-center whitespace-nowrap [grid-area:h4]">емфатичні</div>

      <div class="whitespace-nowrap [grid-area:c0]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἐμὸν" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>
      <div class="whitespace-nowrap [grid-area:d0]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἐμαυτοῦ,-ῆς" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>

      <div class="whitespace-nowrap [grid-area:c1]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="σὸν" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>
      <div class="whitespace-nowrap [grid-area:d1]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="σεαυτοῦ,-ῆς" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>

      <div class="whitespace-nowrap [grid-area:e2] min-[30em]:text-center">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἑαυτοῦ,-ῆς" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>

      <div class="whitespace-nowrap [grid-area:c3]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἡμέτερον" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>
      <div class="whitespace-nowrap [grid-area:d3]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἡμέτερον" />
        {{ ' ' }}
        <Gr :class="ink" text="αὐτῶν" />
        {{ ' ' }}
        <Gr text="φ." />
      </div>

      <div class="whitespace-nowrap [grid-area:c4]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ὑμέτερον" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>
      <div class="whitespace-nowrap [grid-area:d4]">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ὑμέτερον" />
        {{ ' ' }}
        <Gr :class="ink" text="αὐτῶν" />
        {{ ' ' }}
        <Gr text="φ." />
      </div>

      <div class="whitespace-nowrap [grid-area:e5] min-[30em]:text-center">
        <Gr text="τὸν" />
        {{ ' ' }}
        <Gr :class="ink" text="ἑαυτῶν" />
        {{ ' ' }}
        <Gr text="φίλον" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Gr from './GreekSpan.vue'

const ink = 'text-blue-700 dark:text-blue-300'
</script>

<style scoped lang="scss">
.possessive-pronouns {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 1.5rem;
  width: fit-content;
  max-width: 100%;
  margin-inline: auto;

  @media (width >= 64rem) {
    display: grid;
    column-gap: 0.5rem;
    row-gap: 0;
    align-items: baseline;
    grid-template:
      'n0 n0 r0 r0'
      'h1 h2 h3 h4'
      'a0 b0 c0 d0'
      'a1 b1 c1 d1'
      'a2 b2 e2 e2'
      'a3 b3 c3 d3'
      'a4 b4 c4 d4'
      'a5 b5 e5 e5';
  }
}

.possessive-nonrefl,
.possessive-refl {
  display: grid;
  width: fit-content;
  max-width: 100%;
  column-gap: 0.5rem;
  align-items: baseline;

  @media (width >= 64rem) {
    display: contents;
  }
}

.possessive-nonrefl {
  grid-template:
    'n0'
    'h1'
    'a0'
    'a1'
    'a2'
    'a3'
    'a4'
    'a5'
    'h2'
    'b0'
    'b1'
    'b2'
    'b3'
    'b4'
    'b5';

  @media (width >= 30em) {
    grid-template:
      'n0 n0'
      'h1 h2'
      'a0 b0'
      'a1 b1'
      'a2 b2'
      'a3 b3'
      'a4 b4'
      'a5 b5';
  }
}

.possessive-refl {
  grid-template:
    'r0'
    'h3'
    'c0'
    'c1'
    'e2'
    'c3'
    'c4'
    'e5'
    'h4'
    'd0'
    'd1'
    'd3'
    'd4';

  @media (width >= 30em) {
    grid-template:
      'r0 r0'
      'h3 h4'
      'c0 d0'
      'c1 d1'
      'e2 e2'
      'c3 d3'
      'c4 d4'
      'e5 e5';
  }
}
</style>
