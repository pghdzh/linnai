<template>
  <main class="lynae-guide">
    <!-- HERO （保持不变） -->
    <section class="hero">
      <div class="portrait-wrap" role="img" aria-label="琳奈 立绘">
        <img class="portrait" src="./img/avatar.png" alt="琳奈 立绘" />
        <div class="ring"></div>
      </div>

      <h1 class="char-name">
        <span class="zh">琳奈</span>
        <span class="en">LYNAE</span>
      </h1>

      <div class="summary-cards">
        <!-- cards ... 保持不变 -->
        <div class="card">
          <div class="card-title">共鸣属性 | 衍射</div>
          <div class="card-body">
            <img src="/icons/衍射.png" style="width: 40px" alt="衍射" />
          </div>
        </div>
        <div class="card">
          <div class="card-title">武器类型 | 配枪</div>
          <div class="card-body">
            <img src="/icons/枪.png" style="width: 40px" alt="佩枪" />
          </div>
        </div>
        <div class="card">
          <div class="card-title">角色突破素材</div>
          <div class="card-body materials">
            <div class="mat" v-for="m in breakthrough" :key="m.name">
              <img :src="m.icon" alt="" />
              <div class="mat-name">{{ m.name }}</div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-title">技能升级素材</div>
          <div class="card-body materials">
            <div class="mat" v-for="m in skillMats" :key="m.name">
              <img :src="m.icon" alt="" />
              <div class="mat-name">{{ m.name }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 战斗风格（保持不变） -->
    <section class="combat-style">
      <div class="section-head">
        <div class="sect-icon" aria-hidden></div>
        <h2>战斗风格</h2>
      </div>

      <div class="style-list" role="list">
        <div
          class="style-item"
          v-for="s in styles"
          :key="s.title"
          role="listitem"
        >
          <img :src="s.imgUrl" style="width: 40px" alt="" />
          <div class="style-title">{{ s.title }}</div>
        </div>
      </div>
    </section>

    <!-- 出招说明 -->
    <section class="resonance">
      <div class="section-head">
        <h2>出招说明</h2>
      </div>
      <div class="resonance-body">
        <ul class="tips">
          <li>
            拥有共鸣模态·震谐和共鸣模态·集谐两种形态。可在为敌人附加震谐·偏移和集谐·偏移之间灵活选择。
          </li>
          <li>施放爆炸喷涂与视觉冲击时，为全队提供加成。</li>
          <li>延奏技能为下一个登场的角色提供全伤害加深与共鸣解放伤害加深。</li>
        </ul>
      </div>
    </section>

    <section class="resonance">
      <div class="section-head">
        <h2>核心机制</h2>
      </div>
      <div class="resonance-body">
        <ul class="tips">
          <li class="tipsTitle">轮滑形态</li>
          <li>施放常态蓄力时，进入轮滑形态，并获得全新的战斗形态。</li>
          <li class="tipsTitle">普攻·幻光折跃轮</li>
          <li>
            轮滑形态期间，短按跳跃，消耗1/3最大【流光】，造成衍射伤害，命中时为目标附加光致变染，最多连续施放3段。
          </li>
          <li class="tipsTitle">下砸派生</li>
          <li>
            轮滑形态期间，处于空中且【本色】满时，若强化轮滑下砸不处于冷却，可施放强化轮滑下砸，否则可轮滑下砸，命中时附加光致变染。<br />
            施放强化轮滑下砸时，使附近队伍中所有角色的谐度破坏增幅提升。
          </li>
          <li class="tipsTitle">共鸣模态</li>
          <li>
            处于不同共鸣模态时，光致变染将为目标附加【震谐·偏移】或【集谐·偏移】。
          </li>
        </ul>
      </div>
    </section>
    <section class="resonance">
      <div class="section-head">
        <h2>输出流程</h2>
      </div>
      <div class="resonance-body">
        <ul class="tips">
         <li>基础流程：（变奏入场）E-Z（长按满能量）-跳-跳-跳A-R-A-Q</li>
         <li style="color:grey">技能缩写：普攻--A，重击--Z，共鸣技能--E，共鸣解放--R，声骸--Q</li>
        </ul>
      </div>
    </section>

    <!-- 技能详情（手风琴，含详细条目） -->
    <section class="skills">
      <div class="section-head" ref="cardRefs">
        <div class="sect-icon" aria-hidden></div>
        <h2>技能详情</h2>
      </div>

      <div class="skill-list">
        <article
          class="skill-card"
          v-for="(skill, idx) in skills"
          :key="skill.id"
        >
          <header class="skill-head">
            <div>
              <div class="skill-name">{{ skill.name }}</div>
            </div>

            <button
              class="toggle-btn"
              :aria-expanded="openIndex === idx"
              @click="toggle(idx)"
              :aria-controls="'skill-body-' + idx"
            >
              <span class="label" v-if="openIndex === idx">收起</span>
              <span class="label" v-else>展开</span>
              <svg
                class="arrow"
                viewBox="0 0 24 24"
                width="14"
                height="14"
                aria-hidden
              >
                <path
                  d="M6 9l6 6 6-6"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.6"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </button>
          </header>

          <!-- 手风琴过渡（动画） -->
          <transition name="accordion">
            <div
              v-show="openIndex === idx"
              class="skill-body"
              :id="'skill-body-' + idx"
              role="region"
              :aria-hidden="openIndex !== idx"
            >
              <!-- GIF（动作演示） -->
              <div class="skill-demo" v-if="skill.img">
                <img :src="skill.img" alt="" />
              </div>

              <!-- 详细文本（保留原样换行） -->
              <div class="skill-desc">
                <div v-if="skill.lines" class="lines">
                  <template v-for="(item, i) in skill.lines" :key="i">
                    <!-- 支持两种写法：字符串 或 { type:'title'|'text', text:'...' } -->
                    <h4
                      v-if="isTitle(item)"
                      class="line-title"
                      v-html="getText(item)"
                    ></h4>

                    <div v-else class="line" v-html="getText(item)"></div>
                  </template>
                </div>
              </div>
            </div>
          </transition>
        </article>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
import { ref, nextTick } from "vue";
/* 在 script 顶部或合适位置定义一个 refs 数组，用于保存每个 skill-card 的 DOM */
const cardRefs = ref<HTMLElement | null>(null);
function isTitle(item: any) {
  if (!item) return false;
  if (typeof item === "string") {
    // 简单启发式：字符串长度较短且不包含标点，把它当作小标题（可自定义正则）
    return /^[\u4e00-\u9fa5]{1,6}$/.test(item.trim());
  }
  return item.type === "title" || item.type === "subtitle";
}
function getText(item: any) {
  return typeof item === "string" ? item : item.text ?? "";
}
/* 资源占位（替换成真实路径） */
const breakthrough = ref([
  { name: "晓日者的指尖", icon: "/icons/item (2).png" },
  { name: "霜信花", icon: "/icons/item (3).png" },
  { name: "隧花声核", icon: "/icons/item (4).png" },
]);

const skillMats = ref([
  { name: "聚燃体", icon: "/icons/item (5).png" },
  { name: "隧花声核", icon: "/icons/item (4).png" },
  { name: "无妄之羽", icon: "/icons/item (1).png" },
]);

const styles = ref([
  { title: "快速协奏", imgUrl: "/icons/style (1).png" },
  { title: "普攻伤害", imgUrl: "/icons/style (2).png" },
  { title: "伤害加深", imgUrl: "/icons/style (3).png" },
  { title: "共鸣解放伤害加深", imgUrl: "/icons/style (4).png" },
  { title: "震谐响应", imgUrl: "/icons/style (5).png" },
  { title: "集谐响应", imgUrl: "/icons/style (6).png" },
  { title: "谐度破坏增幅", imgUrl: "/icons/style (7).png" },
]);

/* 技能数据：把你给的“逐字内容”完整放进 rawText 或 lines 字段 */
const skills = ref([
  {
    id: "s1",
    name: "常态攻击 · 泛彩流光",
    img: "/skillGIF/A.gif",
    lines: [
      { type: "title", text: "普攻" },
      {
        type: "text",
        text: "短按或长按施放普攻，进行最多3段的连续攻击，造成衍射伤害。",
      },
      { type: "title", text: "空中攻击" },
      { type: "text", text: "消耗耐力进行空中下落攻击，造成衍射伤害。" },
      { type: "title", text: "闪避反击" },
      {
        type: "text",
        text: "成功闪避后一定时间内短按普攻，将会攻击目标，造成衍射伤害。",
      },
      { type: "title", text: "普攻・灵感碰撞" },
      {
        type: "text",
        text: "处于「光学取样」阶段时，如果【溢彩】已满，按住普攻进入蓄力状态。",
      },
      {
        type: "text",
        text: "蓄力期间，每0.2秒将15点【溢彩】转换为12.5%的【流光】，蓄力期间免疫打断且受到伤害降低50%。",
      },
      {
        type: "text",
        text: "松开普攻或【流光】满时，琳奈将根据当前转换的【流光】百分比造成衍射伤害：",
      },
      { type: "text", text: "普攻·灵感碰撞·1级：当前【流光】<50%" },
      { type: "text", text: "普攻·灵感碰撞·2级：50%<当前【流光】<100%" },
      { type: "text", text: "普攻·灵感碰撞·3级：当前【流光】=100%" },
      { type: "title", text: "绮彩巡游·普攻" },
      { type: "text", text: "绮彩巡游状态期间，普攻替换为绮彩巡游·普攻。" },
      { type: "text", text: "进行最多5段的连续攻击，造成衍射伤害。" },
      {
        type: "text",
        text: "【流光】达到120点时，绮彩巡游·普攻第1段和绮彩巡游·普攻第4段的追击能力提升。",
      },
      { type: "title", text: "绮彩巡游·地面重击" },
      {
        type: "text",
        text: "绮彩巡游状态期间，且处于地面时，按住普攻持续施放。琳奈持续消耗耐力攻击目标，造成行射伤害，此次伤害为普攻伤害；松开普攻时，琳奈施放绮彩巡游·跃动集束，造成衍射伤害，此次伤害为普攻伤害。",
      },
      { type: "title", text: "绮彩巡游·空中重击" },
      {
        type: "text",
        text: "绮彩巡游状态期间，且处于空中时，长按普攻施放。消耗耐力攻击目标，造成衍射伤害，此次伤害为普攻伤害。",
      },
      {
        type: "text",
        text: "处于空中时无法刷新该技能释放次数，琳奈为登场角色且处于地面时刷新可释放次数。",
      },
      { type: "title", text: "绮彩巡游·空中攻击" },
      {
        type: "text",
        text: "绮彩巡游状态期间，空中攻击替换为绮彩巡游·空中攻击。",
      },
      { type: "text", text: "消耗耐力进行空中下落攻击，造成衍射伤害。" },
      { type: "title", text: "绮彩巡游·闪避反击" },
      {
        type: "text",
        text: "绮彩巡游状态期间，闪避反击替换为绮彩巡游·闪避反击。",
      },
      {
        type: "text",
        text: "成功闪避后一定时间内短按普攻，将会攻击目标，造成衍射伤害。",
      },
      {
        type: "text",
        text: "施放该技能后，若琳奈处于绮彩巡游，一定时间内短按普攻将会施放绮彩巡游·普攻第2段。",
      },
    ],
  },

  {
    id: "s2",
    name: "共鸣技能 · 琳奈式创想",
    img: "/skillGIF/E.gif",
    lines: [
      { type: "title", text: "琳奈式创想" },
      { type: "text", text: "短按共鸣技能，造成衍射伤害。" },
      {
        type: "text",
        text: "处于绮彩巡游状态时长按共鸣技能，造成衍射伤害，并退出绮彩巡游状态。",
      },
      {
        type: "text",
        text: "施放该技能后一定时间内短按普攻将会施放普攻第2段。",
      },
      { type: "text", text: "琳奈式创想与加色混合共享冷却时间。" },
      { type: "title", text: "加色混合" },
      {
        type: "text",
        text: "绮彩巡游状态期间，处于地面时，短按共鸣技能，造成衍射伤害。",
      },
      {
        type: "text",
        text: "施放该技能期间，一定时间内短按普攻将会施放绮彩巡游·普攻第2段。",
      },
      { type: "text", text: "琳奈式创想与加色混合共享冷却时间。" },
    ],
  },

  {
    id: "s3",
    name: "共鸣解放 · 爆炸喷涂",
    img: "/skillGIF/R.gif",
    lines: [
      {
        type: "text",
        text: "造成行射伤害。施放时使附近队伍中所有角色的伤害加成提升24%，持续30秒。",
      },
      { type: "title", text: "普攻·向着多彩的明天！" },
      {
        type: "text",
        text: "施放共鸣解放·爆炸喷涂一定时间内，短按普攻，可以施放普攻·向着多彩的明天！，造成衍射伤害。",
      },
      {
        type: "text",
        text: "绮彩巡游状态下，施放该技能期间，一定时间内短按普攻将会施放绮彩巡游·普攻第2段。",
      },
    ],
  },

  {
    id: "s4",
    name: "共鸣回路 · 色光混合律",
    img: "/skillGIF/HUI.gif",
    lines: [
      { type: "title", text: "「光学取样」阶段" },
      {
        type: "text",
        text: "琳奈初始处于「光学取样」阶段。「光学取样」阶段下，施放特定技能期间回复【溢彩】。",
      },
      { type: "title", text: "绮彩巡游" },
      {
        type: "text",
        text: "琳奈施放普攻·灵感碰撞时，进入绮彩巡游状态。绮彩巡游状态下，若琳奈处于地面移动状态或施放特定技能的一定时间内，会持续回复【流光】。绮彩巡游状态期间，琳奈无法进入行走状态，且跑步状态和冲刺状态替换为移速更快的自由轮滑和速度轮滑。",
      },
      { type: "title", text: "普攻·幻光折跃" },
      {
        type: "text",
        text: "绮彩巡游状态期间，至少拥有1/3【流光】上限时，跳跃替换为普攻·幻光折跃。消耗1/3最大【流光】，造成行射伤害，命中时为目标附加光致变染，施放一定时间内可以触发成功闪避效果。处于空中时可衔接下一段普攻·幻光折跃，最多连续施放3段，若切换至其他角色则会重置连段。",
      },
      { type: "text", text: "战斗状态期间，每次施放时获得1点【本色】。" },
      {
        type: "text",
        text: "施放普攻·幻光折跃·第1段一定时间内，若处于地面，短按普攻将会施放【绮彩巡游·普攻第2段】。",
      },
      { type: "text", text: "施放普攻·幻光折跃·第2段时，牵引周围目标。" },
      { type: "title", text: "普攻·虹彩飞溅" },
      {
        type: "text",
        text: "绮彩巡游状态期间，拥有3点【本色】且处于空中时，若普攻·视觉冲击处于冷却，短按普攻或共鸣技能，造成衍射伤害，并为命中的目标附加光致变染。",
      },
      { type: "text", text: "施放时消耗3点【本色】。" },
      {
        type: "text",
        text: "施放该技能期间，一定时间内短按普攻将会施放绮彩巡游·普攻第2段。",
      },
      { type: "title", text: "普攻·视觉冲击" },
      {
        type: "text",
        text: "绮彩巡游状态期间，拥有3点【本色】且处于空中时，若该技能不处于冷却，短按普攻或共鸣技能，造成行射伤害，并为命中的目标附加光致变染。",
      },
      {
        type: "text",
        text: "施放时消耗3点【本色】，并使附近队伍中所有角色的谐度破坏增幅提升40点，持续30秒。",
      },
      {
        type: "text",
        text: "施放该技能期间，一定时间内短按普攻将会施放绮彩巡游·普攻第2段。",
      },
      { type: "title", text: "共鸣模态" },
      {
        type: "text",
        text: "普攻·幻光折跃、普攻·虹彩飞溅、普攻·视觉冲击和变奏技能·来点儿颜色瞧瞧命中目标时，为目标附加光致变染。",
      },
      {
        type: "text",
        text: "琳奈可以在共鸣模态·震谐状态和共鸣模态·集谐状态间切换：",
      },
      {
        type: "text",
        text: "·处于共鸣模态·震谐时，光致变染为目标附加【震谐·偏移】，持续25秒。",
      },
      {
        type: "text",
        text: "·处于共鸣模态·集谐时，光致变染为目标附加【集谐·偏移】，持续25秒。",
      },
      { type: "title", text: "震谐响应·光谱解析" },
      {
        type: "text",
        text: "琳奈对范围内处于【震谐·干涉】状态的目标造成衍射伤害，此次伤害为震谐伤害。",
      },
      { type: "title", text: "【溢彩】" },
      { type: "text", text: "上限120点。" },
      {
        type: "text",
        text: "琳奈处于「光学取样」阶段时，施放普攻、琳奈式创想、空中攻击、闪避反击期间回复【溢彩】。",
      },
      { type: "text", text: "【溢彩】满时，可施放普攻·灵感碰撞。" },
      { type: "text", text: "退出「光学取样」阶段时清除所有【溢彩】。" },
      { type: "title", text: "【流光】" },
      { type: "text", text: "上限120点。" },
      { type: "text", text: "绮彩巡游状态下：" },
      {
        type: "text",
        text: "·处于地面/攀爬移动状态，或地面成功闪避，或施放绮彩巡游·普攻、绮彩巡游·地面重击、绮彩巡游·空中重击、绮彩巡游·闪避反击、加色混合、地面闪避技能、变奏技能、普攻·向着多彩的明天！的一定时间内，每秒回复20%的【流光】。",
      },
      {
        type: "text",
        text: "·处于地面/攀爬/游泳待机状态、不在场时、或施放上述技能的一定时间后，每秒失去20%的【流光】。",
      },
      { type: "text", text: "·不处于上述状态时，【流光】不会持续回复或失去。" },
      { type: "text", text: "退出绮彩巡游时清除所有【流光】。" },
      {
        type: "text",
        text: "【流光】达到120时，轮滑速度进一步提升，速度轮滑期间会持续消耗体力。",
      },
      { type: "title", text: "【本色】" },
      { type: "text", text: "上限3点。" },
      {
        type: "text",
        text: "处于战斗状态时，每次施放普攻·幻光折跃时，获得1点【本色】。拥有3点【本色】时，可施放普攻·虹彩飞溅和普攻·视觉冲击。",
      },
      { type: "text", text: "退出绮彩巡游状态时清除所有【本色】。" },
    ],
  },

  {
    id: "s5",
    name: "变奏技能 · 来点颜色瞧瞧！",
    img: "/skillGIF/Next.gif",
    lines: [
      {
        type: "text",
        text: "造成衍射伤害，命中时为目标附加光致变染。",
      },

      {
        type: "text",
        text: "施放时，如果处于「光学取样」阶段，回复100点【溢彩】。",
      },
    ],
  },

  {
    id: "s6",
    name: "延奏技能 · 有空一起兜风！",
    img: "/skillGIF/延奏.gif",
    lines: [
      {
        type: "text",
        text: "造成100%的衍射伤害。下一个登场的角色全伤害加深15%，共鸣解放伤害加深25%，持续14秒，若切换至其他角色则该效果提前结束。",
      },

      {
        type: "text",
        text: "施放延奏技能时，退出绮彩巡游状态。",
      },
    ],
  },

  {
    id: "s7",
    name: "谐度破坏·光谱解析",
    img: "",
    lines: [
      { type: "title", text: "能力概述" },
      {
        type: "text",
        text: "琳奈拥有为目标附加【震谐·偏移】或【集谐·偏移】的能力。",
      },
      {
        type: "text",
        text: "琳奈拥有响应【震谐·干涉】和【集谐·干涉】的能力。",
      },
      { type: "title", text: "震谐响应·光谱解析" },
      {
        type: "text",
        text: "队伍中的角色对目标造成【谐度破坏】伤害并使其进入【震谐·干涉】状态时，琳奈将施放震谐响应·光谱解析，同一目标每8秒仅可受到1次该伤害。",
      },
      { type: "title", text: "集谐响应" },
      {
        type: "text",
        text: "目标每有一层【集谐·干涉】效果，琳奈自身的每点谐度破坏增幅会使自身对该目标造成的最终伤害提升0.12%。琳奈在编队中时，目标的【集谐·干涉】效果的层数上限增加1层。",
      },
      { type: "title", text: "谐度破坏" },
      {
        type: "text",
        text: "目标【偏谐值】满时，琳奈可对其施放【谐度破坏】。",
      },
    ],
  },
  {
    id: "s8",
    name: "固有技能·永不褪色！",
    img: "",
    lines: [
      { type: "title", text: "普攻·视觉冲击·颜料" },
      {
        type: "text",
        text: "施放普攻·视觉冲击后，琳奈会在地面留下颜料。处于颜料内的目标会被持续附加光致变染，每2秒触发一次，持续5秒。",
      },
      {
        type: "text",
        text: "颜料存在时，切换共鸣模态不会影响该光致变染的附加效果。",
      },
      { type: "title", text: "科考摩托适配" },
      {
        type: "text",
        text: "琳奈处于队伍中时，科考摩托的动能储备上限提升600点。",
      },
      {
        type: "text",
        text: "驾驶科考摩托时，自动进入绮彩巡游状态，且每秒回复20%的【流光】。",
      },
    ],
  },
  {
    id: "s9",
    name: "固有技能·《自适应光学在生活中的实际应用》",
    img: "",
    lines: [
      { type: "title", text: "变奏技能·来点儿颜色瞧瞧" },
      {
        type: "text",
        text: "施放变奏技能·来点儿颜色瞧瞧时，9秒内自身的衍射伤害提升25%。",
      },
      { type: "title", text: "光学迷彩" },
      {
        type: "text",
        text: "绮彩巡游状态期间，若琳奈不处于战斗状态，施放地面后闪时会为自身附加光学迷彩，持续15秒，施放非闪避技能或切换至其他角色时移除。若进行场景、玩法、功能交互、或进入战斗时，将强制移除光学迷彩。拥有光学迷彩时，琳奈进入目标的警戒范围将不会进入战斗状态。",
      },
    ],
  },
]);

const openIndex = ref<number | null>(0);

function toggle(idx: number) {
  openIndex.value = openIndex.value === idx ? null : idx;

  // 等待 DOM 更新后滚动
  nextTick(() => {
    cardRefs.value.scrollIntoView({ behavior: "smooth", block: "start" });
  });
}
</script>

<style lang="scss" scoped>
@use "sass:color";

/* 颜色变量（琳奈风格） */
$mint: #3fcbb7;
$coral: #ff9bbf;
$holo-grad: linear-gradient(90deg, #9be8d8 0%, #b6f0ff 55%, #ffd1ea 100%);
$text-deep: #053938;
$soft: rgba(6, 29, 29, 0.06);

/* 页面容器 */
.lynae-guide {
  --pad: 16px;
  padding: var(--pad);
  padding-top: max(env(safe-area-inset-top), 66px);
  padding-bottom: max(env(safe-area-inset-bottom), 24px);
  font-family: Inter, "Noto Sans SC", "PingFang SC", sans-serif;
  color: $text-deep;
  background: linear-gradient(180deg, #f7fffc 0%, #eefdf9 100%);
  min-height: 100vh;
  -webkit-text-size-adjust: 100%;
  -webkit-tap-highlight-color: transparent;
}

/* HERO */
.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  padding-top: 8px;

  .portrait-wrap {
    position: relative;
    width: min(56vw, 300px);
    max-width: 360px;
    aspect-ratio: 1/1;
    border-radius: 999px;
    overflow: visible;
    display: grid;
    place-items: center;
  }

  .portrait {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 999px;
    box-shadow: 0 14px 40px rgba(63, 203, 183, 0.06);
    border: 6px solid rgba(255, 255, 255, 0.88);
    transform: translateY(2px);
    background: radial-gradient(
      circle at 40% 30%,
      rgba(255, 255, 255, 0.5),
      rgba(255, 255, 255, 0.08)
    );
  }

  .ring {
    position: absolute;
    inset: -8px;
    border-radius: 999px;
    pointer-events: none;
    box-shadow: 0 0 36px rgba($mint, 0.18);
    background: conic-gradient(
      from 140deg,
      rgba($mint, 0.16),
      rgba($coral, 0.045),
      rgba($mint, 0.06)
    );
    transform: rotate(-6deg) scale(1.04);
    z-index: -1;
    filter: blur(6px);
  }

  .char-name {
    text-align: center;
    margin: 0;
    .zh {
      display: block;
      font-size: 28px;
      font-weight: 900;
      color: color.scale($text-deep, $lightness: -6%);
      letter-spacing: 0.6px;
    }
    .en {
      display: block;
      font-size: 12px;
      color: rgba($text-deep, 0.6);
      margin-top: 2px;
      letter-spacing: 3px;
    }
  }

  /* 信息卡格 */
  .summary-cards {
    width: 100%;
    max-width: 960px;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin-top: 6px;

    .card {
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.86),
        rgba(255, 255, 255, 0.72)
      );
      border-radius: 12px;
      padding: 12px;
      box-shadow: 0 8px 22px rgba($soft, 0.6);
      border: 1px solid rgba($mint, 0.06);

      .card-title {
        font-size: 13px;
        font-weight: 700;
        color: color.scale($text-deep, $lightness: -8%);
        margin-bottom: 8px;
      }

      .card-body {
        display: flex;
        align-items: center;
        gap: 10px;

        .icon {
          width: 40px;
          height: 40px;
          fill: none;
          stroke: rgba($text-deep, 0.12);
          stroke-width: 1.6;
        }

        .text {
          font-weight: 700;
          color: color.scale($text-deep, $lightness: -6%);
        }

        &.materials {
          gap: 8px;
          flex-wrap: wrap;
          .mat {
            display: flex;
            align-items: center;
            gap: 8px;
            flex: 1;
            min-width: 120px;
            img {
              width: 36px;
              height: 36px;
              object-fit: cover;
              border-radius: 8px;
              border: 1px solid rgba($mint, 0.06);
              background: #fff;
            }
            .mat-name {
              font-size: 12px;
              color: rgba($text-deep, 0.86);
            }
          }
        }
      }
    }
  }
}

/* 战斗风格 */
.combat-style {
  margin-top: 24px;
  max-width: 960px;
  margin-left: auto;
  margin-right: auto;

  .section-head {
    display: flex;
    gap: 10px;
    align-items: center;
    margin-bottom: 12px;

    h2 {
      margin: 0;
      font-size: 18px;
      font-weight: 800;
      color: color.scale($text-deep, $lightness: -6%);
    }
    .sect-icon {
      width: 6px;
      height: 34px;
      background: $mint;
      border-radius: 4px;
      opacity: 0.9;
    }
  }

  .style-list {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    padding: 8px 0;
  }

  .style-item {
    background: rgba(255, 255, 255, 0.9);
    border: 1px solid rgba($mint, 0.06);
    border-radius: 10px;
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    align-items: center;
    flex: 1;
    min-width: 120px;
    max-width: calc(50% - 6px);
    box-shadow: 0 8px 20px rgba($soft, 0.04);
    .style-icon {
      width: 36px;
      height: 36px;
      display: grid;
      place-items: center;
    }
    .style-title {
      font-weight: 700;
      color: color.scale($text-deep, $lightness: -4%);
      font-size: 13px;
      text-align: center;
    }
  }
}

/* 出招说明 */
.resonance {
  margin-top: 24px;
  max-width: 960px;
  margin-left: auto;
  margin-right: auto;

  .section-head {
    display: flex;
    gap: 10px;
    align-items: center;
    margin-bottom: 12px;

    h2 {
      margin: 0;
      font-size: 18px;
      font-weight: 800;
      color: color.scale($text-deep, $lightness: -6%);
    }
  }

  .resonance-body {
    background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.98),
      rgba(255, 255, 255, 0.94)
    );
    border-radius: 12px;
    padding: 16px;
    border: 1px solid rgba($mint, 0.06);
    color: rgba($text-deep, 0.9);

    .tips {
      margin: 0;
      padding-left: 18px;
      li {
        line-height: 1.6;
      }
      .tipsTitle {
        margin-top: 12px;
        font-weight: bolder;
        color: #3fcbb7;
      }
    }
  }
}

/* 技能手风琴 */
.skills {
  margin-top: 24px;
  max-width: 960px;
  margin-left: auto;
  margin-right: auto;

  .section-head {
    margin-bottom: 12px;

    h2 {
      margin: 0;
      font-size: 18px;
      font-weight: 800;
      color: color.scale($text-deep, $lightness: -6%);
    }
  }

  .skill-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .skill-card {
    background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.96),
      rgba(250, 255, 253, 0.96)
    );
    border-radius: 12px;
    border: 1px solid rgba($mint, 0.06);
    box-shadow: 0 10px 26px rgba($soft, 0.04);
    overflow: hidden;

    .skill-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px;
      gap: 12px;

      .skill-name {
        font-weight: 800;
        color: color.scale($text-deep, $lightness: -6%);
        font-size: 16px;
      }

      .toggle-btn {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        background: linear-gradient(
          180deg,
          rgba($mint, 0.06),
          rgba($coral, 0.03)
        );
        border: none;
        padding: 10px 14px;
        border-radius: 8px;
        font-weight: 700;
        font-size: 14px;
        color: color.scale($text-deep, $lightness: -6%);
        cursor: pointer;
        transition: all 160ms ease;
        min-height: 44px; /* 最小触摸目标尺寸 */
      }

      .toggle-btn:active {
        transform: scale(0.98);
        background: linear-gradient(
          180deg,
          rgba($mint, 0.1),
          rgba($coral, 0.06)
        );
      }

      .toggle-btn .arrow {
        transition: transform 260ms ease;
      }

      .toggle-btn[aria-expanded="true"] .arrow {
        transform: rotate(180deg);
      }
    }

    /* 过渡容器样式 */
    .skill-body {
      padding: 16px;
      border-top: 1px dashed rgba($mint, 0.06);
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.98),
        rgba(255, 255, 255, 0.96)
      );
    }

    .skill-demo {
      display: flex;
      justify-content: center;
      padding-bottom: 12px;
      img {
        width: 100%;
        max-width: 520px;
        border-radius: 8px;
      }
    }

    .skill-desc {
      font-family: "Noto Serif SC", "Noto Sans SC", "Inter", sans-serif;
      color: rgba($text-deep, 0.94);
      font-size: 15px;
      line-height: 1.7;
      padding-top: 6px;

      .line-title {
        font-size: 16px;
        font-weight: 800;
        margin: 16px 0 8px 0;
        color: color.scale($text-deep, $lightness: -6%);
        letter-spacing: 0.2px;
      }

      .line {
        margin: 8px 0;
        white-space: pre-wrap;
        color: rgba($text-deep, 0.92);
      }
    }
  }
}

/* 手风琴动画 */
.accordion-enter-from,
.accordion-leave-to {
  max-height: 0;
  opacity: 0;
  transform: translateY(-6px);
  overflow: hidden;
}
.accordion-enter-to,
.accordion-leave-from {
  max-height: 1400px;
  opacity: 1;
  transform: translateY(0);
}
.accordion-enter-active,
.accordion-leave-active {
  transition: max-height 320ms cubic-bezier(0.2, 0.8, 0.2, 1),
    opacity 220ms ease, transform 260ms cubic-bezier(0.2, 0.8, 0.2, 1);
  overflow: hidden;
}

/* ===================== 移动端适配 ===================== */

/* 中等屏幕 (平板) */
@media (max-width: 768px) {
  .lynae-guide {
    --pad: 14px;
    padding-top: max(env(safe-area-inset-top), 64px);
  }

  .hero {
    .portrait-wrap {
      width: min(60vw, 280px);
    }

    .char-name {
      .zh {
        font-size: 24px;
      }
      .en {
        font-size: 11px;
      }
    }
  }

  .combat-style {
    .style-item {
      min-width: calc(50% - 6px);
      max-width: calc(50% - 6px);
    }
  }
}

/* 小屏幕 (大手机) */
@media (max-width: 640px) {
  .hero {
    .summary-cards {
      grid-template-columns: 1fr;
      gap: 10px;

      .card-body.materials {
        .mat {
          min-width: calc(50% - 8px);
          max-width: calc(50% - 8px);
        }
      }
    }
  }

  .combat-style {
    .style-list {
      gap: 8px;
    }

    .style-item {
      min-width: calc(50% - 4px);
      max-width: calc(50% - 4px);
      padding: 10px;
    }
  }

  .skills {
    .skill-card {
      .skill-head {
        padding: 14px;

        .skill-name {
          font-size: 15px;
        }

        .toggle-btn {
          padding: 8px 12px;
          font-size: 13px;
          min-height: 40px;
        }
      }

      .skill-body {
        padding: 14px;
      }

      .skill-desc {
        font-size: 14px;
        line-height: 1.6;

        .line-title {
          font-size: 15px;
        }
      }
    }
  }
}

/* 超小屏幕 (小手机) */
@media (max-width: 480px) {
  .lynae-guide {
    --pad: 12px;
    padding-top: max(env(safe-area-inset-top), 62px);
  }

  .hero {
    gap: 12px;

    .portrait-wrap {
      width: min(70vw, 240px);
    }

    .portrait {
      border-width: 4px;
    }

    .ring {
      inset: -6px;
      filter: blur(4px);
    }

    .char-name {
      .zh {
        font-size: 22px;
      }
      .en {
        font-size: 10px;
        letter-spacing: 2px;
      }
    }

    .summary-cards {
      .card {
        padding: 10px;

        .card-title {
          font-size: 12px;
        }

        .card-body.materials {
          gap: 6px;

          .mat {
            min-width: 100%;
            max-width: 100%;

            img {
              width: 32px;
              height: 32px;
            }

            .mat-name {
              font-size: 11px;
            }
          }
        }
      }
    }
  }

  .combat-style {
    margin-top: 20px;

    .section-head {
      h2 {
        font-size: 16px;
      }
    }

    .style-list {
      gap: 6px;
    }

    .style-item {
      min-width: calc(50% - 3px);
      max-width: calc(50% - 3px);
      padding: 8px;

      .style-title {
        font-size: 12px;
      }
    }
  }

  .resonance {
    margin-top: 20px;

    .section-head {
      h2 {
        font-size: 16px;
      }
    }

    .resonance-body {
      padding: 12px;

      .tips {
        padding-left: 16px;

        li {
          font-size: 14px;
          margin: 6px 0;
        }
      }
    }
  }

  .skills {
    margin-top: 20px;

    .section-head {
      h2 {
        font-size: 16px;
      }
    }

    .skill-card {
      border-radius: 10px;

      .skill-head {
        padding: 12px;
        flex-direction: column;
        align-items: flex-start;
        gap: 8px;

        .skill-name {
          font-size: 14px;
        }

        .toggle-btn {
          align-self: stretch;
          justify-content: center;
        }
      }

      .skill-body {
        padding: 12px;
      }

      .skill-demo {
        img {
          max-height: 200px;
          object-fit: contain;
        }
      }

      .skill-desc {
        font-size: 13px;

        .line-title {
          font-size: 14px;
          margin: 12px 0 6px;
        }
      }
    }
  }
}

/* 超超小屏幕 (iPhone SE 等) */
@media (max-width: 360px) {
  .hero {
    .portrait-wrap {
      width: min(80vw, 200px);
    }
  }

  .combat-style {
    .style-item {
      min-width: 100%;
      max-width: 100%;
    }
  }

  .hero .summary-cards .card-body.materials .mat {
    flex-direction: column;
    text-align: center;
    gap: 4px;

    .mat-name {
      font-size: 10px;
    }
  }
}

/* 横屏优化 */
@media (max-height: 500px) and (orientation: landscape) {
  .lynae-guide {
    padding-top: max(env(safe-area-inset-top), 62px);
    padding-bottom: max(env(safe-area-inset-bottom), 12px);
  }

  .hero {
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;

    .portrait-wrap {
      width: 120px;
      order: 1;
    }

    .char-name {
      order: 2;
      text-align: left;
      flex: 1;
      min-width: 120px;
    }

    .summary-cards {
      order: 3;
      grid-template-columns: repeat(2, 1fr);
    }
  }
}

/* 深色模式支持 */
@media (prefers-color-scheme: dark) {
  .lynae-guide {
    background: linear-gradient(180deg, #0a2523 0%, #051716 100%);
    color: #e0f8f5;
  }

  $text-deep: #e0f8f5;
  $soft: rgba(224, 248, 245, 0.1);

  .hero,
  .combat-style,
  .resonance,
  .skills {
    .card,
    .style-item,
    .resonance-body,
    .skill-card {
      background: linear-gradient(
        180deg,
        rgba(20, 40, 38, 0.9),
        rgba(15, 35, 33, 0.8)
      );
      border-color: rgba($mint, 0.15);
      color: #e0f8f5;
    }
  }

  .hero .portrait {
    border-color: rgba(20, 40, 38, 0.9);
  }
}
</style>