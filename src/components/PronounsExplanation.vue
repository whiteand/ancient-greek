<template>
  <SectionSubheader id="pronouns-personal">Особові займенники</SectionSubheader>
  <PersonalPronounsTable />
  <ul class="list-disc pl-5">
    <li>
      Форми <strong>3-ї ос.</strong> є <strong>зворотними</strong>; замість незворотних займенників
      уживається неемфатичний займенник {{ ' ' }}
      <Gr text="αὐτός, -ή, -όν" />
      {{ ' ' }}(у непрямих відмінках) і емфатичний {{ ' ' }}
      <Gr text="ἐκεῖνος, -η, -ο" />
      {{ ' ' }}чи {{ ' ' }}
      <Gr text="οὗτος, αὕτη, τοῦτο" />
      {{ ' ' }}(див. вказівні займенники). Середній називний і знахідний — {{ ' ' }}
      <Gr text="αὐτό" />.
    </li>
    <li>
      Замість форм {{ ' ' }}
      <Gr text="σεαυτόν, ἑαυτόν" />
      {{ ' ' }}тощо вживаються також форми {{ ' ' }}
      <Gr text="σαυτόν, αὑτόν" />
      {{ ' ' }}тощо.
    </li>
    <li>
      Приклад: {{ ' ' }}
      <Gr text="λέγω περὶ σοῦ" />
      {{ ' ' }}
      <em>говорю про тебе</em>, але {{ ' ' }}
      <Gr text="λέγεις περὶ σαυτοῦ" />
      {{ ' ' }}
      <em>говориш про себе</em>. Наголошені форми непрямих відмінків однини вживаються після
      прийменників і для підкреслення.
    </li>
  </ul>

  <SectionSubheader id="pronouns-possessive">Присвійні займенники</SectionSubheader>
  <PossessivePronounsTable />
  <p>
    Зворотні приклади в таблиці наведено в знахідному відмінку, бо так кажуть про своє, коли власник
    сам є підметом. Ці займенники відмінюються і в інших відмінках.
  </p>
  <DemonstrativeRelativePronounsTable />
  <ul class="list-disc pl-5">
    <li>
      Займенники {{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="ὅδε" />
      {{ ' ' }}= <em>цей</em> (про присутнє чи наступне),{{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="οὗτος" />
      {{ ' ' }}= <em>той</em> (про попереднє, вже сказане);{{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="ἐκεῖνος" />,{{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="-η" />,{{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="-ο" />
      {{ ' ' }}= <em>он той</em> (про віддалене = лат. <em>ille</em>) відмінюються як прикметники
      трьох закінчень I та II відміни: лише наз. + зн. одн. сер. закінчується на {{ ' ' }}
      <Gr class="text-blue-700 dark:text-blue-300" text="-ο" />. Уточнення: {{ ' ' }}
      <Gr text="ὅδε" />
      {{ ' ' }}відмінюється як артикль із {{ ' ' }}
      <Gr text="-δε" />
      {{ ' ' }}(сер. наз. і зн. {{ ' ' }} <Gr text="τόδε" />), {{ ' ' }}
      <Gr text="οὗτος" />
      {{ ' ' }}— за зразком артикля (сер. наз. і зн. {{ ' ' }} <Gr text="τοῦτο" />), {{ ' ' }}
      <Gr text="ἐκεῖνος" />
      {{ ' ' }}має форми {{ ' ' }} <Gr text="ἐκείνη" />, {{ ' ' }} <Gr text="ἐκεῖνο" />.
    </li>
    <li>
      Позиція вказівних займенників відрізняється від присвійних: {{ ' ' }}
      <Gr text="ὅδε ὁ ἀνήρ" />
      {{ ' ' }}або {{ ' ' }}<Gr text="ὁ ἀνὴρ ὅδε" />. Звичайно вказівний стоїть перед артиклем або
      після іменника. Присвійний прикметник стоїть між артиклем і іменником або після іменника з
      повтореним артиклем: {{ ' ' }} <Gr text="ὁ ἐμὸς φίλος" />, {{ ' ' }}
      <Gr text="ὁ φίλος ὁ ἐμός" />.
    </li>
    <li>
      Іноді сюди зараховують і займенник {{ ' ' }}<Gr text="αὐτός, -ή, -ό" />, що має функції:
      <ul class="mt-1 list-none pl-1">
        <li>
          – заступну (заступає особові та присвійні займенники 3-ї ос., у непрямих відмінках):
          {{ ' ' }}
          <Gr text="ἔχω αὐτήν" />
          {{ ' ' }}
          <em>маю її</em>,{{ ' ' }}
          <Gr text="ὁ φίλος αὐτοῦ" />
          {{ ' ' }}
          <em>його друг</em>
        </li>
        <li>
          – видільну (= <em>сам</em>; лат. <em>ipse</em>): {{ ' ' }}
          <Gr text="αὐτὸς ὁ πατήρ" />
          {{ ' ' }}чи {{ ' ' }}
          <Gr text="ὁ πατὴρ αὐτός" />
          {{ ' ' }}
          <em>батько сам</em>
        </li>
        <li>
          – ототожнювальну (= <em>той самий</em>): {{ ' ' }}
          <Gr text="ὁ αὐτὸς ἀνήρ" />
          {{ ' ' }}
          <em>той самий чоловік</em>
        </li>
      </ul>
    </li>
  </ul>
</template>

<script setup lang="ts">
import Gr from './GreekSpan.vue'
import SectionSubheader from './SectionSubheader.vue'
import PersonalPronounsTable from './PersonalPronounsTable.vue'
import PossessivePronounsTable from './PossessivePronounsTable.vue'
import DemonstrativeRelativePronounsTable from './DemonstrativeRelativePronounsTable.vue'
</script>
