<template>
  <div class="megumi-page" aria-live="polite">
    <main class="container" ref="mainContainer">
      <!-- HERO 区域 -->
      <header class="hero" role="banner">
        <div class="left-col">
          <button class="avatar-card">
            <picture class="avatar-wrap">
              <img
                src="@/assets/images1/avatar.jpg"
                class="avatar"
                loading="lazy"
                decoding="async"
              />
            </picture>
            <div class="avatar-meta">
              <span class="avatar-badge">共鸣能力：折光溢彩</span>
            </div>
          </button>
        </div>
        <div class="right-col" ref="metaCard">
          <div class="hero-panel">
            <h1 class="name">
              琳奈
              <span class="jp">（星炬学院的预科学生）</span>
            </h1>
            <p class="subtitle">以涂鸦与摩托，重绘自由之路。</p>
            <p class="lead">个性张扬的外表下充满活力与力量。</p>
          </div>
        </div>
      </header>

      <section id="resonance-status" class="card overview">
        <div class="card-head">
          <h2>共鸣状况</h2>
        </div>
        <div class="two-col">
          <div class="text-block">
            <p>
              「调自深空联合：星炬学院学生档案」 「共鸣能力检验报告
              RA2906-G」<br />
              学生姓名：琳奈 是否具有适格者资质：否<br />
              共鸣能力概述：受试样本拉贝尔曲线波动规律、具有显著周期性特征，检测结果判断为先天型共鸣者，声痕位于左侧大腿后方。<br />
              根据入学前提交的个人档案与学生自述，对象天生对可见光敏感，喜欢复杂、罕见的色彩，能够通过「颜料罐」改变小范围内可见光的波长或频率，随心所欲“调制”自己想要的颜色，并多用于制作喷涂用”颜料“，根据检测，该颜料性状与工业颜料不同，材质更接近非实体光学投影。<br />
              此外，根据部分学生的目击反馈，对象能够通过调整身边可见光的波长，干扰频率检测仪的正常工作，从视觉与频率感知层面均能达到近似“隐身”的效果……<br />
              “不管怎样，别再让她用这个能力逃课了。”<br />
              “……还有，昨天光矩部外墙上那个巨大的猫猫头涂鸦是不是也是她干的？”
            </p>
          </div>
        </div>
      </section>

      <!-- 新增三大主题区域 -->
      <section id="food" class="card special-section">
        <div class="card-head">
          <h2>“新的旅程”</h2>
        </div>
        <div class="content two-col">
          <div class="img-area">
            <img src="./img/item1.png" loading="lazy" decoding="async" />
          </div>
          <div class="text-block">
            <p>
              通过入学考试后，琳奈获得了真正属于自己的录取通知书，正式成为了星炬学院的学生。这一封薄薄的录取通知书曾开启了一个新的未知旅途，而她终于能够真正随心而行，选择自己想要的人生与想要停留的归所。
            </p>
          </div>
        </div>
      </section>
      <section id="shattered-crystal" class="card special-section">
        <div class="card-head">
          <h2>“违规”零件组</h2>
        </div>
        <div class="content two-col">
          <div class="img-area">
            <img src="./img/item2.png" loading="lazy" decoding="async" />
          </div>
          <div class="text-block">
            <p>
              一个装满各种机车改装零件和功能模块的箱子，包括但不限于烟花挂载模块、折叠形滑翔翼，便携煮面车斗……随便挑一个都是会让S.I.G.M.A先生红灯狂闪百米冲刺前来拦车的程度。<br />
              “我只是做出来试试看，并没有真的装在载具上哦！”每每提到藏于宿舍中的混沌零件，当事人总是如是解释。
            </p>
          </div>
        </div>
      </section>

      <section id="cyclic-clock" class="card special-section">
        <div class="card-head">
          <h2>仙人掌抱枕</h2>
        </div>
        <div class="content two-col">
          <div class="img-area">
            <img src="./img/item3.png" loading="lazy" decoding="async" />
          </div>
          <div class="text-block">
            <p>
              受琳奈帮助的同学送给琳奈的入学礼物。据说是出自琳奈最喜欢的新联邦公路电影中的经典形象。<br />
              青翠柔软的植物形状抱枕，没有尖刺，也不是生长于砂砾之中，而是安安静静地躺在宿舍柔软的床铺上，守护着每一段光影十色的梦境……如果忽视它风格独特的表情的话。<br />
              “嗯？这个抱枕？挺可爱的呀！这个可是重映限量款！”
            </p>
          </div>
        </div>
      </section>

      <section id="collective-album" class="card special-section">
        <div class="card-head">
          <h2>炫彩妙妙杯面</h2>
        </div>
        <div class="content two-col">
          <div class="img-area">
            <img src="./img/food.png" loading="lazy" decoding="async" />
          </div>
          <div class="text-block">
            <p>
              琳奈特制版午夜妙妙杯面，在她最喜欢的口味基础上进行了改良，煮出来时冒出的水蒸气不知为何竟然是炫彩的霓虹色。据说在某个深夜，有同学在通宵实验之后打开了这杯泡面，灰暗的实验室一角悠悠升起了彩色的雾气，令人误以为自己产生了幻觉……
            </p>
          </div>
        </div>
      </section>

      <section
        id="timeline"
        class="card timeline"
        aria-labelledby="timeline-heading"
      >
        <div class="card-head">
          <h2 id="timeline-heading">共鸣链详解</h2>
        </div>
        <div class="tl-wrap" role="list">
          <div class="vl" aria-hidden="true"></div>
          <ol class="tl-list">
            <li
              v-for="(ev, i) in timeline"
              :key="i"
              class="tl-item"
              role="listitem"
              tabindex="0"
              :aria-label="``"
            >
              <div class="tl-card">
                <h3 class="tl-title">第 {{ i + 1 }} 链 · {{ ev.title }}</h3>
                <p class="tl-desc">{{ ev.desc }}</p>
              </div>
            </li>
          </ol>
        </div>
      </section>

      <section class="ll-stories" ref="storyRef">
        <div class="card" role="region" aria-labelledby="stories-title">
          <header class="card-head">
            <h2 id="stories-title" class="card-title">琳奈纪事</h2>
          </header>

          <main class="card-body">
            <transition name="fade-slide" mode="out-in">
              <article
                :key="items[current].id"
                :id="`panel-${items[current].id}`"
                class="story"
                role="tabpanel"
                :aria-labelledby="`tab-${items[current].id}`"
              >
                <h3 class="story-head">{{ items[current].title }}</h3>
                <div
                  class="story-content"
                  v-html="items[current].content"
                ></div>
              </article>
            </transition>
          </main>

          <footer class="card-foot">
            <button class="nav-btn" @click="prev" aria-label="上一则故事">
              ‹
            </button>
            <div class="pager">{{ current + 1 }} / {{ items.length }}</div>
            <button class="nav-btn" @click="next" aria-label="下一则故事">
              ›
            </button>
          </footer>
        </div>
      </section>
    </main>
    <div class="floating-chibis">
      <img
        v-for="(pet, i) in chibiList"
        :key="i"
        :src="pet.src"
        :style="{ top: pet.top + 'px', left: pet.left + 'px' }"
        class="chibi-img"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick } from "vue";
import gsap from "gsap";

const timeline = ref([
  {
    title: "应是肆意挥洒的年华",
    desc: `普攻·幻光折跃的伤害倍率提升120%。
颜料的持续时间提升100%，每6秒将处于颜料范围内的敌人向颜料中心进行一次牵引。
施放普攻·幻光折跃和普攻·视觉冲击期间免疫打断。
「光学取样」阶段期间，处于非战斗状态大于2秒时，回复120点【溢彩】，每2秒触发一次。`,
  },
  {
    title: "驶向光彩交绘的彼方",
    desc: `全伤害加深25%。
延奏技能额外获得以下效果：
施放延奏技能时，使下一个登场的角色全伤害加深25%，持续14秒，若切换至其他角色则该效果提前结束`,
  },
  {
    title: "为一瞬的绚烂",
    desc: `普攻·视觉冲击和普攻·虹彩飞溅的伤害倍率提升90%。
战斗状态期间，【流光】大于等于120点时，每1秒获得一层预调色，上限25层。每层预调色使加色混合造成的衍射伤害提高55%。施放加色混合期间不会获得预调色，加色混合结束时，移除所有预调色。【流光】小于120点时，每0.5秒失去一层预调色。
非战斗状态期间，【流光】大于等于120点时，每0.5秒获取一层预调色，【流光】小于120点时，每1秒失去一层预调色。`,
  },
  {
    title: "灰影随风呼啸而去",
    desc: `攻击力提高20%。`,
  },
  {
    title: "不羁未来的映想",
    desc: `共鸣解放·爆炸喷涂的伤害倍率提升70%。`,
  },
  {
    title: "以「我」为名的真彩",
    desc: `每次施放绮彩巡游·跃动集束或绮彩巡游·空中重击时，为自身叠加1层心之彩，最多叠加3层，每层心之彩使目标受到普攻·虹彩飞溅和普攻·视觉冲击的伤害提高30%。施放普攻·虹彩飞溅或普攻·视觉冲击后，移除所有心之彩。
施放普攻·幻光折跃时，刷新绮彩巡游·空中重击的可施放次数。
施放绮彩巡游·空中重击期间免疫打断且受到伤害降低30%。
施放延奏技能·有空一起兜风！时，琳奈不会退出绮彩巡游状态。
【流光】上限由120提升至360。且【流光】达到上限时，轮滑速度进一步提升。
施放变奏技能时，若处于绮彩巡游状态，回复120点【流光】。`,
  },
]);


const items = [
  {
    id: "1",
    title: "逃课记录",
    content: `星炬学院的教务系统里，关于“琳奈同学”的逃课记录，堪称一部丰富多彩的奇幻冒险日志。

当学生们坐在阶梯教室聆听莫克莱尔教授讲解世界文化史时，琳奈正趴在离教室数公里外的某棵树上，小心翼翼地为一窝刚出生的鼴雀幼崽加固巢穴。

当同学们在训练场进行战斗演练时，琳奈的身影正出现在深空文献中心，帮助一位急得快哭出来的光矩能源学部学生，从一堆杂乱无章的损毁文件中还原出对她的毕业设计的至关重要的实验数据。

那双曾习惯于握紧武器、破译安全系统的手，在拿着喷罐肆意挥洒色彩时，竟也带着一种精准的温柔。

这位活力四射的学生似乎总是闲不下来，仿佛每一刻都有新的事物吸引她的注意。她的逃课理由千奇百怪：“帮助前辈追捕逃跑的毕业设计”，“试图调整食堂智能机械的调味程序却导致它们集体‘罢工’”，甚至是“观测到环境模拟舱中的霜信花出现异常光谱波动，需立即记录”。

一开始，沃斯老师对此头痛不已。直到她收到工学部送来的报告，上面记录着琳奈同学在虚质磁暴中驱车保全了预计下次在冰原探索使用的勘测仪器；直到学生们对某位“志愿者”的感谢信塞满了意见箱；直到莫克莱尔教授在一次光矩能源小组会议上，有些兴奋地展示了一组来自“特殊观测点”前所未有的清晰光谱数据，备注是：“匿名学员提供，建议纳入教学案例。”

看着琳奈那份长得离谱却又充满奇功的“逃课”记录，沃斯老师不由得苦笑。

这位总是不在课堂上的少女，她的足迹却遍布学院的每一个角落，用一种看似出格的方式，守护着心目中的“归所”。

“……但是，检讨还是要写的哦。”
“好……”
少女垂头丧气地离开办公室，却又忍不住因老师无奈却温和的目光而悄悄弯起了眼睛。`,
  },
  {
    id: "2",
    title: "盘桓的暗影",
    content: `夜色中的港口如同一头沉默的巨兽，她站在码头，呼吸与风声融为一体。手中的枪纹丝不动，黑洞洞的枪口就如同她沉静无波的眼睛，紧紧锁定着对面人的眉心。

即使被冰冷的枪口抵住额头，“任务目标”声音仍然平稳，他神色讥讽，直直望向她的眼睛：“我们都知道这只是一场博弈游戏，你只是更大的谎言中一枚微不足道的棋子。”

“看看你，如此……专业，但为了一个虚假的承诺，值得吗？想想看，放下枪，离开这里，你可以拥有一个全新的身份，去任何想去的地方……”

“你以为自己能够隐瞒多久？”

——你以为自己能够隐瞒多久？

心脏在寂静中狂跳，冷汗从她的额角渗出，那股她以为早已遗忘的麻木与恐惧再次将全身攫住。

“……住口。”

她听到自己的声音变为了压抑的嘶吼，扣动扳机的手指微微颤抖。

“砰——！”

扳机尚未按下，却凭空出现一声枪响，灯光忽然亮起，她因此微微一震，那滴摇摇欲坠的冷汗终于落下，滴在手中的道具枪上。

掌声倏然如同潮水般涌来。

“卡——就是这个感觉！非常棒！”

“……琳奈学姐！！好厉害！”

“阿提斯特，你的音效又进早了！”

琳奈如梦初醒般地缓缓眨了眨眼睛，全息投影的布景褪去，视线中不再只是冰冷的黑白，色彩仿佛从手心开始铺展，将她的世界再次点亮。

方才被她枪口所指的“任务目标”兴奋地凑过来，眼中闪烁的不再是讥讽与威胁，而是纯粹的兴奋与崇拜。

“演得太帅气了，简直就像真的特工一样！”

“……”

——没错，她是在话剧社，替代在野外科考中受伤的社团前辈排练话剧，这是一个改编自新联邦经典特工电影的故事。

而在某一瞬间，她以为自己再次……

“琳奈……？你怎么了？”

“……没事”，琳奈扯出一个微笑，有些夸张得摆了摆手，“……太入戏了，哈哈哈，都怪亚楠的剧本写得太精彩！”

欢声笑语再次充斥着排练教室，众人忙着更换下一场的布景和道具，琳奈坐在角落，社长走过来在她的手中塞了一瓶汽水。

“琳奈，你真的不打算加入话剧社？你的演技真的绝了！”社长兴奋地握拳，“我已经想到了一个很适合你的角色，下一次庆典的时候——”

“抱歉社长，我还是……”

“唉……没事，我知道你哪个社团都没加，也就随口问问，不过如果你以后还想来，我们随时欢迎！等等……格曼，那个道具不能那么放！！”

看着社长迅速闪现去拯救道具的背影，琳奈攥紧了手中的汽水。

——你以为自己能够隐瞒多久？

那句刺痛她的台词仍在耳边盘旋。

——你以为自己还能够留在这里多久？

她不知道，也不愿去想。

所以，不必思考未来，只要享受当下就好。`,
  },

  {
    id: "3",
    title: "风已转向",
    content: `起初，她只是将它们当做病毒邮件。

在清晨、课间、深夜，或是与朋友肆意欢笑的瞬间，那些意义不明的赤红色乱码都会无端出现在终端中，像是一根针悄然埋入心间，沿着心脏与血管的搏动而游走。

她花了一些时间破译这些乱码，最后还原出的信息令她如坠冰窟。

残星会。

或许早在捡到那封录取通知书时她便已经察觉，但仍下意识地抱有侥幸，只是她不愿深想，沉浸在比她的梦境还要美好许多的学院时光中。

——直到她收到了那条“任务”。

「入侵研究院系统，获取并篡改海维夏探测器参数。」

她知道换日仪式对与深空联合和拉海洛的意义，也知道海维夏探测器在其中扮演着怎样重要的角色，一个巨大的阴谋在拉海洛的暗处蔓延，在那一刻琳奈清晰地意识到，拉海洛或许会因为她的选择而陷入险境，她不认为一个叛逃的佣兵有能力为如此庞大的组织带来威胁，但这个念头始终在她的心中盘旋不散。

星炬学院，冰原下的”乌托邦“，她已经将它当做了自己的归所，是否还能够视而不见，心安理得地享受她的“校园生活”？

意识到这样下去总有一天会无法隐瞒，她决定做个了断。

第一步，是摆脱”内应“的身份。

按下发送键的指尖微微颤抖，那是她第一条作为“残星会内应”编撰的讯息。

「目标数据已提取，当面交接。」

随信附带的坐标处于虚诞虫栖息地附近，枪响过后，虚质磁暴会替她卷走一切痕迹。

讯息发出，她倚在摩托旁，望向拉海洛的天穹。

风已经转向，这一次——不再有回头路。`,
  },

  {
    id: "4",
    title: "黑与金",
    content: `她原本以为这不过是又一次灰色的、黑色的、像是石膏一般惨白的任务——解决几个对联邦有潜在危害的可疑分子。

至于为什么还是潜在就需要被解决，她一向不被允许过问。

她看着那个身影在暗巷中仓皇逃窜，黑暗中追猎的不止她一人，数条红色的细线交错着幽灵般锁瞄准、锁定，随后在寂静中带来终结。

粗重的呼吸带着细微的电流声通过监听耳麦传来。

"不必担心……我会在约定时间抵达拉海洛……星炬学院……"

"一定会完成……会长交付的……任务……"

徒劳的挣扎。

走近时，那缕残存的气息已然消逝。

这本该是一次稀松平常的任务。

但这次有所不同，那录取通知书上一抹烫金的颜色，像是惨白石膏上的沾染的一点油彩，又像是从裂缝中透出的一点点光，她的视线无端地被它吸引。

「琳奈」——那张印刷精美的纸片上的名字像是命运给她开了一个半真半假的玩笑。她俯身捡起，轻轻抚去纸面上的灰尘与血污，暗色的发丝被那抹金色折射出明亮的光斑。

点亮了她心中从未因麻木的佣兵生活而真正熄灭的，向往自由的火焰。

“是来自新联邦的琳奈同学，对吧？”

面对教师的询问，她有些心虚的卷了卷刚染的头发，曾经的黑棕色变为了流丽的浅金色，但她还是保留了几缕原本的发色。

她点了点头，露出一个她认为最阳光灿烂的笑容，“嗯。”

“不必紧张，我们知道新联邦对共鸣者的态度……但在拉海洛，你是完全自由的，所有的机会、知识会平等地向每个人开放。”

她沉默地看着教师翻看着她随意填写的学生档案，她曾经因为任务做过不同的伪装，但没有任何一次像今天这样令她感到紧张。

“咦？爱好和兴趣爱好这一栏是空着的……”

糟糕，她应该填点什么的……比如涂鸦？她的确喜欢在做完任务之后在现场来上几笔，是从一个电影里学来的……但佣兵不能暴露身份，所以她最终都会擦掉……还有机车，飙车时掠过耳边的风能让她短暂地感到畅快，那风仿佛能吹散一切，留下片刻纯粹的色彩。

……这些，已经可以算是她的“爱好”了吗？

“没关系。”看着琳奈明显开始陷入思考的样子，那位戴帽子的长发女士含笑合上手中的档案，将崭新的学生证放在她的掌心。

“在这里慢慢找就好。”`,
  },

  {
    id: "5",
    title: "由此开始的故事",
    content: `重新入学的生活与从前相比，似乎并没有什么十分明显的变化。

清晨的第一节课仍然会令人摇头晃脑地昏昏欲睡，但她已经能够娴熟地在老师的眼刀砸过来前，自认为不着痕迹地装作在埋头记笔记——一模一样的笔记她已经记过一遍，同样的课也上过一遍……所以！她会犯困，也是情有可原。

课间的活动仍然安排得满满当当，帮工学部的前辈测试新的载具引擎、替话剧社的舞台打造炫酷的“转场特效”、偶尔写一写检讨……

与之前不同的，是拉着那位曾经是“后辈”，现在已经与她站在同一起跑线的同伴一起，去学院食堂品尝一些“新滋味”。

入学之后的【TA】愈发忙碌，这是难得的一次相聚，他们此刻正并肩坐在星环广场的长椅上，分享着琳奈刚买的新口味“灌装惊喜”。

她原本会因沉默而不安，总会想方设法地令自己忙起来，但此时在心底蔓延的只有安宁和惬意。

琳奈转头望向那仿佛始终沉静的侧脸，那双金色的眼眸此时却因为品尝到过于“惊喜”的怪味微微瞪大，她不由得笑了起来，想起了他们初遇的时候，【TA】似乎也是类似的神情。

那时的琳奈并不知道从天而降的【玩家名】是否目睹了她实施计划的那一刻。她看着从地上站起来的【TA】，指尖下意识地扣向扳机，眼中冷静的狠戾在看到那张飘落的录取通知书时转瞬即逝，她忽然意识到——

——自己不再是那个行走在黑暗中的“佣兵”，只是个想要过着自己向往的自由生活的，普普通通的学生。

她立刻收起武器，冷汗直冒——她是不是不小心撞飞了要入学的新同学！？这个后果比她劣迹斑斑的考勤表还要严重！如果这个人不愿意和她和解，她就完蛋了！

那时的她伸手，慌慌张张地将【玩家名】拉起来，带上她的摩托后座，与此同时，虚诞虫自地面蜿蜒前行，带着即将孕育完成的阴谋向他们攻击而来。

她那时未曾想到，真正属于琳奈的故事，从那一刻就已经开始。
`,
  },
];
const current = ref(0);

function select(index) {
  current.value = index;
  // 将焦点移回当前 tab（便于无障碍与键盘导航）
  const id = `tab-${items[index].id}`;
  const el = document.getElementById(id);
  if (el) el.focus();
}
const storyRef = ref<HTMLElement | null>(null);

function prev() {
  current.value = (current.value - 1 + items.length) % items.length;
  select(current.value);
  storyRef.value.scrollIntoView({ behavior: "smooth", block: "start" });
}

function next() {
  current.value = (current.value + 1) % items.length;
  select(current.value);
  storyRef.value.scrollIntoView({ behavior: "smooth", block: "start" });
}
interface Chibi {
  src: string;
  top: number;
  left: number;
}

const chibiList = ref<Chibi[]>([]);
onMounted(async () => {
  // 1. 基础配置信息
  const total = 6;
  let pickCount = 3; // 每次抽取 3 张
  const vw = window.innerWidth;
  const vh = window.innerHeight;
  const isMobile = window.innerWidth <= 768;
  // 如果已知单张小人图片的宽高，可避免超出边界；
  // 假设小人图片宽 100px、高 100px，按需替换：
  const imgWidth = 100;
  const imgHeight = 100;

  // 2. Fisher–Yates 洗牌函数
  function shuffle(array) {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
    return array;
  }

  // 3. 随机选出 3 个编号
  if (isMobile) {
    pickCount = 1;
  }
  const nums = shuffle(Array.from({ length: total }, (_, k) => k + 1));
  const picks = nums.slice(0, pickCount);

  // 4. 生成随机位置并填充 chibiList
  chibiList.value = []; // 先清空
  picks.forEach((i) => {
    chibiList.value.push({
      src: `/QImages/1 (${i}).webp`,
      left: Math.random() * (vw - imgWidth), // 保证不超出左右边界
      top: Math.random() * (vh - imgHeight), // 保证不超出上下边界
    });
  });

  // 2. 等 img 渲染到 DOM
  await nextTick();

  // 3. 给每个小人绑定 GSAP 动画
  const imgs = document.querySelectorAll<HTMLImageElement>(".chibi-img");
  imgs.forEach((img, index) => {
    const padding = 200; // 边缘预留空间
    // ✅ 初始出场动画（闪现）
    gsap.fromTo(
      img,
      { opacity: 0, scale: 0.5 },
      {
        opacity: 1,
        scale: 1,
        duration: 0.8,
        ease: "back.out(2)",
        delay: 0.2 * index,
      }
    );

    // ✅ 鼠标靠近闪避
    img.addEventListener("mouseenter", () => {
      gsap.killTweensOf(img);

      gsap.to(img, {
        x: "+=" + ((Math.random() - 0.5) * 400).toFixed(0),
        y: "+=" + ((Math.random() - 0.5) * 400).toFixed(0),
        duration: 1.2,
        ease: "back.out(2)",
        onComplete: () => {
          // 闪避完成后，再重新启用动画
          animate(img);
        },
      });
    });

    const animate = (img: HTMLImageElement) => {
      let { x, y } = img.getBoundingClientRect();
      let deltaX = (Math.random() - 0.5) * 200;
      let deltaY = (Math.random() - 0.5) * 200;

      // 预测一下偏移后的位置
      let nextX = x + deltaX;
      let nextY = y + deltaY;

      // 校正：防漂出左、右、上、下边界
      if (nextX < padding) deltaX = padding - x;
      if (nextX + img.width > window.innerWidth - padding)
        deltaX = window.innerWidth - padding - (x + img.width);
      if (nextY < padding) deltaY = padding - y;
      if (nextY + img.height > window.innerHeight - padding)
        deltaY = window.innerHeight - padding - (y + img.height);

      gsap.to(img, {
        x: `+=${deltaX.toFixed(0)}`,
        y: `+=${deltaY.toFixed(0)}`,
        rotation: `+=${((Math.random() - 0.5) * 60).toFixed(0)}`,
        duration: 2 + Math.random() * 2,
        ease: "power1.inOut",
        onComplete: () => animate(img),
      });
    };
    animate(img);
  });
});
</script>

<style scoped lang="scss">
@use "sass:color";

/* 琳奈风格 — 泉光映影：薄荷 / 珊瑚 / 珠光全息 */
$mint-start: #e9fffb; // 顶部高光（偏纸感）
$mint-end: #d7fff6; // 主体柔和渐变
$mint-core: #3fcbb7; // 薄荷主色（标识）
$seafoam: #9feee2; // 柔光
$coral-accent: #ff9bbf; // 珊瑚点缀（口香糖粉）
$pearl: #ffffff; // 珠光高光
$text-deep: #053938; // 主文字（浅底上）
$text-muted: rgba(5, 57, 56, 0.62);
$glass-border: rgba(63, 210, 187, 0.08);
$soft-shadow: rgba(6, 29, 29, 0.06);
$holo-grad: linear-gradient(90deg, #9be8d8 0%, #b6f0ff 55%, #ffd1ea 100%);

/* 固定浮动小 chibi 层（薄荷珊瑚风格） */
.floating-chibis {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 99;

  .chibi-img {
    position: absolute;
    width: 80px;
    user-select: none;
    transform-origin: center center;
    pointer-events: auto;

    filter: drop-shadow(0 6px 16px rgba(3, 56, 50, 0.15)) saturate(1.1)
      brightness(1.05);
    transition: transform 360ms cubic-bezier(0.2, 0.9, 0.2, 1);
  }
}

/* 页面主体 */
.megumi-page {
  position: relative;
  min-height: 100vh;
  background: linear-gradient(
    180deg,
    $mint-start 0%,
    $mint-end 72%,
    $seafoam 100%
  );
  font-family: "Noto Sans SC", system-ui, -apple-system, "Segoe UI", Roboto,
    Arial;
  color: $text-deep;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  padding: clamp(20px, 4vw, 80px);
  box-sizing: border-box;
  padding-top: 60px;

  &.reduced-motion * {
    transition: none !important;
    animation: none !important;
  }

  .container {
    position: relative;
    z-index: 10;
    max-width: 1100px;
    margin: 0 auto;
    padding: clamp(12px, 2vw, 40px);
  }
}

/* ========== HERO 区域（明亮薄荷 + 珠光效果） ========== */
.hero {
  position: relative;
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 28px;
  align-items: start;
  padding: 24px;
  margin-bottom: 24px;
  background: rgba($pearl, 0.72);
  border-radius: 24px;
  border: 1px solid $glass-border;
  backdrop-filter: blur(12px);
  box-shadow: 0 12px 40px rgba(6, 29, 29, 0.08), inset 0 1px 0 rgba($pearl, 0.8),
    0 0 0 1px rgba($pearl, 0.4);

  /* 全息效果点缀 */
  &::after {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 24px;
    background: $holo-grad;
    opacity: 0.03;
    z-index: -1;
    pointer-events: none;
  }

  .left-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    z-index: 6;
  }

  .avatar-card {
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.9) 0%,
      rgba($seafoam, 0.2) 100%
    );
    border-radius: 20px;
    padding: 16px;
    display: grid;
    justify-items: center;
    gap: 12px;
    border: 1px solid $glass-border;
    box-shadow: 0 12px 32px $soft-shadow, inset 0 1px 0 rgba($pearl, 0.9);
    cursor: pointer;
    transition: all 400ms cubic-bezier(0.2, 0.9, 0.2, 1);
    width: 100%;
    position: relative;
    overflow: hidden;

    /* 微妙的珊瑚色高光 */
    &::before {
      content: "";
      position: absolute;
      top: 0;
      left: -100%;
      width: 60%;
      height: 100%;
      background: linear-gradient(
        90deg,
        transparent,
        rgba($coral-accent, 0.08),
        transparent
      );
      transition: left 600ms ease;
    }

    &:hover {
      transform: translateY(-8px) scale(1.02);
      box-shadow: 0 24px 60px rgba(6, 29, 29, 0.12),
        inset 0 1px 0 rgba($pearl, 0.9), 0 0 20px rgba(63, 203, 183, 0.1);

      &::before {
        left: 100%;
      }
    }
  }

  .avatar-wrap {
    width: 100%;
    display: block;
    border-radius: 14px;
    overflow: hidden;
    box-shadow: 0 8px 24px rgba(3, 56, 50, 0.12);
  }

  .avatar {
    width: 100%;
    height: auto;
    border-radius: 14px;
    display: block;
    transition: all 500ms cubic-bezier(0.2, 0.9, 0.2, 1);
    filter: brightness(1.05) saturate(1.1);
  }

  .avatar-card:hover .avatar {
    transform: scale(1.04);
    filter: brightness(1.08) saturate(1.15);
  }

  .avatar-meta {
    display: flex;
    gap: 8px;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
  }

  .avatar-badge {
    font-size: 0.9rem;
    color: $mint-core;
    background: rgba($pearl, 0.9);
    padding: 8px 16px;
    border-radius: 999px;
    border: 1px solid rgba($mint-core, 0.15);
    font-weight: 600;
    box-shadow: 0 4px 12px rgba(3, 56, 50, 0.08);
  }

  .right-col {
    display: flex;
    flex-direction: column;
    gap: 16px;
    z-index: 6;
  }

  .hero-panel {
    position: relative;
    z-index: 6;
    padding: 24px;
    border-radius: 20px;
    background: rgba($pearl, 0.85);
    backdrop-filter: blur(10px);
    border: 1px solid $glass-border;
    box-shadow: 0 8px 32px rgba(6, 29, 29, 0.06),
      inset 0 1px 0 rgba($pearl, 0.9);
  }

  .name {
    font-size: clamp(2rem, 3.5vw, 3rem);
    margin: 0;
    font-weight: 900;
    letter-spacing: 0.5px;
    line-height: 1.1;
    display: inline-block;
    background: $holo-grad;
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    position: relative;
    text-shadow: 0 4px 12px rgba(3, 56, 50, 0.1);
  }

  .jp {
    font-size: 1rem;
    color: $mint-core;
    margin-left: 8px;
    font-weight: 500;
    opacity: 0.9;
  }

  .subtitle {
    margin: 12px 0 0;
    font-size: 1.15rem;
    color: $text-muted;
    font-weight: 600;
    line-height: 1.4;
    font-style: italic;
  }

  .lead {
    margin: 16px 0 0;
    color: $text-deep;
    opacity: 0.9;
    line-height: 1.7;
    max-width: 72ch;
    font-size: 1.05rem;
  }
}

/* ========== 通用卡片（珠光半透明 + 薄荷边框） ========== */
.card {
  margin-top: 28px;
  background: rgba($pearl, 0.82);
  border-radius: 20px;
  padding: 28px;
  box-shadow: 0 12px 40px rgba(6, 29, 29, 0.08), inset 0 1px 0 rgba($pearl, 0.9);
  backdrop-filter: blur(8px);
  color: $text-deep;
  border: 1px solid $glass-border;
  transition: all 400ms cubic-bezier(0.2, 0.9, 0.2, 1);
  position: relative;
  overflow: hidden;



  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 24px 60px rgba(6, 29, 29, 0.12),
      inset 0 1px 0 rgba($pearl, 0.9), 0 0 0 1px rgba($mint-core, 0.1);
  }

  h2 {
    margin: 0 0 16px 0;
    font-size: 1.5rem;
    color: $mint-core;
    position: relative;
    z-index: 1;
  }

  .card-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    position: relative;
    z-index: 1;

    /* 标题装饰线 */
    &::after {
      content: "";
      display: block;
      width: 60px;
      height: 3px;
      background: $holo-grad;
      border-radius: 3px;
      margin-top: 8px;
    }
  }
}

/* overview 双栏布局 */
.overview .two-col {
  display: flex;
  gap: 32px;
  flex-wrap: wrap;
  margin-top: 16px;
  position: relative;
  z-index: 1;
}

.overview .text-block {
  flex: 1 1 40%;
  min-width: 280px;
  line-height: 1.7;
  color: $text-deep;
  font-size: 1.05rem;
}

/* special-section：薄荷珊瑚主题 */
.special-section {
  position: relative;
  overflow: hidden;

  .content {
    display: flex;
    gap: 32px;
    align-items: center;
    margin-top: 20px;
    position: relative;
    z-index: 1;
  }

  .img-area {
    flex: 0 0 220px;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 12px 32px rgba(3, 56, 50, 0.12);
    transition: all 400ms cubic-bezier(0.2, 0.9, 0.2, 1);

    &:hover {
      transform: scale(1.03) rotate(1deg);
      box-shadow: 0 20px 48px rgba(3, 56, 50, 0.18),
        0 0 0 1px rgba($mint-core, 0.1);
    }

    img {
      width: 100%;
      height: auto;
      display: block;
      transition: transform 500ms ease;
    }

    &:hover img {
      transform: scale(1.05);
    }
  }

  .text-block {
    flex: 1;
    line-height: 1.7;
    color: $text-deep;
    font-size: 1.05rem;
  }
}

/* ll-stories — 珠光薄荷主题 */
.ll-stories {
  .card {
    width: min(1200px, 100%);
    border-radius: 20px;
    color: $text-deep;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  .card-head {
    padding: 20px 24px;
    border-bottom: 1px solid rgba($mint-core, 0.1);
    display: flex;
    flex-direction: column;
    gap: 12px;
    position: relative;
    z-index: 1;

    .card-title {
      font-size: 1.8rem;
      font-weight: 800;
      background: $holo-grad;
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: 0.5px;
    }
  }

  .card-body {
    padding: 24px;
    min-height: 200px;
    position: relative;
    background: linear-gradient(
      180deg,
      rgba($pearl, 0.5),
      rgba($seafoam, 0.05)
    );
  }

  .story {
    color: $text-deep;

    .story-head {
      font-size: 1.4rem;
      color: $coral-accent;
      font-weight: 700;
      margin-bottom: 12px;
      position: relative;
      display: inline-block;

      &::after {
        content: "";
        position: absolute;
        bottom: -4px;
        left: 0;
        width: 40px;
        height: 3px;
        background: $holo-grad;
        border-radius: 3px;
      }
    }

    .story-content {
      line-height: 1.8;
      color: $text-deep;
      white-space: pre-wrap;
      font-size: 1.05rem;
    }
  }

  .card-foot {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 16px 24px;
    border-top: 1px solid rgba($mint-core, 0.1);
    background: rgba($pearl, 0.8);
    position: relative;
    z-index: 1;

    .nav-btn {
      background: $pearl;
      border: 1px solid rgba($mint-core, 0.2);
      color: $mint-core;
      padding: 10px 16px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 1.2rem;
      font-weight: 600;
      transition: all 300ms ease;
      box-shadow: 0 4px 12px rgba(3, 56, 50, 0.08);

      &:hover {
        background: $mint-core;
        color: $pearl;
        transform: translateY(-2px);
        box-shadow: 0 8px 20px rgba(63, 203, 183, 0.2);
      }

      &:active {
        transform: translateY(0);
      }
    }

    .pager {
      color: $text-muted;
      font-size: 1rem;
      font-weight: 600;
      padding: 6px 16px;
      background: rgba($pearl, 0.9);
      border-radius: 999px;
      border: 1px solid rgba($mint-core, 0.1);
    }
  }

  /* 切换动画：清新缓动 */
  .fade-slide-enter-active,
  .fade-slide-leave-active {
    transition: all 400ms cubic-bezier(0.2, 0.9, 0.2, 1);
  }

  .fade-slide-enter-from {
    opacity: 0;
    transform: translateY(12px) scale(0.98);
  }

  .fade-slide-enter-to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }

  .fade-slide-leave-from {
    opacity: 1;
    transform: translateY(0);
  }

  .fade-slide-leave-to {
    opacity: 0;
    transform: translateY(-12px) scale(0.98);
  }
}

/* timeline（薄荷竖线 + 珠光节点） */
.timeline {
  position: relative;

  .tl-wrap {
    position: relative;
    padding: 32px 20px 20px 120px;
  }

  .vl {
    position: absolute;
    left: 96px;
    top: 40px;
    bottom: 30px;
    width: 4px;
    border-radius: 6px;
    background: $holo-grad;
    opacity: 0.6;
    box-shadow: 0 4px 16px rgba(3, 56, 50, 0.1);
  }

  .tl-list {
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .tl-item {
    position: relative;
    display: flex;
    gap: 24px;
    align-items: flex-start;
    margin: 28px 0;
    transition: transform 400ms cubic-bezier(0.2, 0.9, 0.2, 1);

    /* 时间线节点 */
    &::before {
      content: "";
      position: absolute;
      left: -40px;
      top: 0;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: $pearl;
      border: 3px solid $mint-core;
      box-shadow: 0 0 0 4px rgba($pearl, 0.8),
        0 6px 16px rgba(63, 203, 183, 0.3);
      z-index: 2;
      transition: all 300ms ease;
    }

    &:hover::before {
      background: $coral-accent;
      border-color: $coral-accent;
      transform: scale(1.2);
    }
  }

  .tl-card {
    border-radius: 16px;
    padding: 20px 24px;
    width: calc(100% - 40px);
    background: rgba($pearl, 0.9);
    border: 1px solid $glass-border;
    transition: all 400ms cubic-bezier(0.2, 0.9, 0.2, 1);
    position: relative;
    z-index: 2;
    box-shadow: 0 8px 24px rgba(6, 29, 29, 0.06);
  }

  .tl-item:hover .tl-card,
  .tl-item:focus-within .tl-card {
    transform: translateY(-8px);
    box-shadow: 0 20px 48px rgba(6, 29, 29, 0.12),
      0 0 0 1px rgba($mint-core, 0.1);
  }

  .tl-title {
    margin: 0 0 8px 0;
    font-size: 1.2rem;
    color: $mint-core;
    display: flex;
    align-items: baseline;
    gap: 8px;

    &::before {
      content: "✦";
      color: $coral-accent;
      font-size: 0.9rem;
    }
  }

  .tl-desc {
    margin: 0;
    color: $text-deep;
    opacity: 0.9;
    white-space: pre-wrap;
    line-height: 1.7;
  }
}

/* 浮动音符（薄荷珊瑚风格） */
.floating-note {
  position: absolute;
  font-size: 16px;
  color: $coral-accent;
  opacity: 0.8;
  transform-origin: center;
  animation: note-float 5s ease-in-out infinite;
  filter: drop-shadow(0 4px 12px rgba(255, 155, 191, 0.2));
  z-index: 5;
}

/* 动画关键帧（清新风格） */
@keyframes note-float {
  0% {
    transform: translateY(0) rotate(-5deg) scale(1);
    opacity: 0.7;
  }
  50% {
    transform: translateY(-20px) rotate(5deg) scale(1.05);
    opacity: 1;
  }
  100% {
    transform: translateY(0) rotate(-5deg) scale(1);
    opacity: 0.7;
  }
}

/* 响应式：小屏适配 */
@media (max-width: 980px) {
  .hero {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 20px;
  }

  .avatar-card {
    width: 180px;
    margin: 0 auto;
  }

  .hero-panel {
    padding: 20px;
  }

  .name {
    font-size: 2rem;
  }

  .subtitle {
    font-size: 1.05rem;
  }

  .lead {
    font-size: 1rem;
  }

  .card {
    padding: 20px;
    border-radius: 16px;
  }

  .overview .two-col {
    flex-direction: column;
  }

  .special-section .content {
    flex-direction: column;
    gap: 20px;
  }

  .special-section .img-area {
    flex: 0 0 auto;
    width: 100%;
    max-width: 280px;
    margin: 0 auto;
  }

  .ll-stories {
    .card {
      border-radius: 16px;
    }

    .card-head {
      padding: 16px 20px;
    }

    .card-body {
      padding: 20px;
      min-height: 180px;
    }

    .card-foot {
      padding: 12px 20px;
    }
  }

  .timeline {
    overflow: visible;
  }

  .timeline .tl-wrap {
    padding-left: 20px !important;
    padding-right: 20px;
  }

  .timeline .vl {
    display: none !important;
  }

  .timeline .tl-item {
    display: block !important;
    margin: 20px 0 !important;
    width: 100%;

    &::before {
      left: 0;
      top: -10px;
    }
  }

  .timeline .tl-card {
    width: 100% !important;
    padding: 16px !important;
    margin-top: 12px;
  }
}

/* 超小屏幕优化 */
@media (max-width: 480px) {
  .megumi-page {
    padding: 16px;
    padding-top: 40px;
  }

  .container {
    padding: 12px;
  }

  .hero {
    padding: 16px;
  }

  .card {
    padding: 16px;
    margin-top: 20px;
  }
}
</style>