<script setup>
const navLinks = [
  { label: "菜单", href: "#menu" },
  { label: "空间", href: "#story" },
  { label: "预订", href: "#reservation" },
];

const serviceItems = [
  { label: "今日晚餐", value: "17:30 - 22:30" },
  { label: "人均预算", value: "¥280 起" },
  { label: "地址", value: "衡山路 88 号" },
];

const features = [
  {
    number: "01",
    title: "跟着季节做菜",
    text: "每天从新鲜蔬果、海鲜和小农食材里挑选灵感，让餐桌多一点自然的惊喜。",
  },
  {
    number: "02",
    title: "厨房就在眼前",
    text: "炭火的香气、锅里的声响和师傅的手艺都看得见，像在朋友家等一道刚出锅的菜。",
  },
  {
    number: "03",
    title: "好喝也好聊",
    text: "我们准备了轻松好入口的酒和饮品，适合慢慢吃、慢慢聊，把夜晚留得更久一点。",
  },
];

const dishes = [
  {
    name: "炭烤春鸡 · 青柠香草汁",
    description: "低温腌渍后上炭火，外皮焦香，配烤蒜泥和季节沙拉。",
    price: "¥20",
  },
  {
    name: "番茄清汤 · 海鲈鱼",
    description: "熟成番茄做清澈汤底，搭配轻煎海鲈鱼和罗勒油。",
    price: "¥138",
  },
  {
    name: "手工宽面 · 牛肝菌奶油",
    description: "宽面每日现做，酱汁收得浓而不腻，最后刨上帕玛森。",
    price: "¥126",
  },
  {
    name: "柚子奶冻 · 橄榄油海盐",
    description: "轻盈酸香的收尾，适合搭配一杯微甜白葡萄酒。",
    price: "¥58",
  },
];

const stats = [
  { value: "36", label: "餐位" },
  { value: "12", label: "吧台位" },
  { value: "4.8", label: "顾客评分" },
];

const guestOptions = ["2 位", "3 位", "4 位", "5-8 位"];

function handleSubmit(event) {
  event.preventDefault();
}
</script>

<template>
  <header class="site-header" aria-label="主导航">
    <a class="brand" href="#top" aria-label="南林餐厅首页">
      <span class="brand-mark">南</span>
      <span>南林餐厅</span>
    </a>
    <nav class="nav-links" aria-label="页面导航">
      <a v-for="link in navLinks" :key="link.href" :href="link.href">
        {{ link.label }}
      </a>
    </nav>
    <a class="nav-action" href="tel:+8613800000000">电话订位</a>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <img
        class="hero-image"
        src="/assets/restaurant-hero.png"
        alt="暖色灯光下的餐厅、开放厨房和当季餐盘"
      />
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <p class="eyebrow">Seasonal Table · Shanghai</p>
        <h1 id="hero-title">把晚餐做成值得停留的时刻</h1>
        <p class="hero-copy">
          南林以当季食材、炭火香气和精致但松弛的服务，呈现一场适合约会、聚会与独自小酌的城市晚餐。
        </p>
        <div class="hero-actions" aria-label="主要操作">
          <a class="button primary" href="#reservation">预订座位</a>
          <a class="button secondary" href="#menu">查看菜单</a>
        </div>
      </div>
      <aside class="service-panel" aria-label="今日服务信息">
        <div v-for="item in serviceItems" :key="item.label">
          <span>{{ item.label }}</span>
          <strong>{{ item.value }}</strong>
        </div>
      </aside>
    </section>

    <section class="intro band" aria-label="餐厅特色">
      <div class="intro-text">
        <p class="section-kicker">Our Kitchen</p>
        <h2>把新鲜食材，做成一桌热乎的心意。</h2>
      </div>
      <div class="intro-grid">
        <article v-for="feature in features" :key="feature.number">
          <span>{{ feature.number }}</span>
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.text }}</p>
        </article>
      </div>
    </section>

    <section class="menu-section" id="menu" aria-labelledby="menu-title">
      <div class="section-heading">
        <p class="section-kicker">Menu Highlights</p>
        <h2 id="menu-title">今晚值得点的几道菜</h2>
      </div>
      <div class="menu-list">
        <article v-for="dish in dishes" :key="dish.name" class="dish">
          <div>
            <h3>{{ dish.name }}</h3>
            <p>{{ dish.description }}</p>
          </div>
          <strong>{{ dish.price }}</strong>
        </article>
      </div>
    </section>

    <section class="story-section band" id="story" aria-labelledby="story-title">
      <div class="story-copy">
        <p class="section-kicker">The Room</p>
        <h2 id="story-title">安静、近人，带一点晚风的热闹。</h2>
        <p>
          空间保留了老房子的木梁和窗洞，用低照度灯光、长吧台与半开放餐桌区，让每一桌都保有刚好的距离。
        </p>
      </div>
      <div class="stats" aria-label="餐厅数据">
        <div v-for="item in stats" :key="item.label">
          <strong>{{ item.value }}</strong>
          <span>{{ item.label }}</span>
        </div>
      </div>
    </section>

    <section class="reservation" id="reservation" aria-labelledby="reservation-title">
      <div>
        <p class="section-kicker">Reservation</p>
        <h2 id="reservation-title">预订今晚的位置</h2>
        <p>
          接受 1 至 8 人订位。生日、纪念日或过敏忌口可以提前备注，我们会在开餐前与你确认。
        </p>
      </div>
      <form class="booking-form" @submit="handleSubmit">
        <label>
          姓名
          <input type="text" name="name" placeholder="你的姓名" />
        </label>
        <label>
          日期
          <input type="date" name="date" />
        </label>
        <label>
          人数
          <select name="guests">
            <option v-for="option in guestOptions" :key="option">
              {{ option }}
            </option>
          </select>
        </label>
        <button type="submit">提交预订</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div>
      <strong>南林餐厅</strong>
      <p>衡山路 88 号 · 周二至周日 17:30 - 22:30</p>
    </div>
    <a href="mailto:hello@nanzhi.example">hello@nanzhi.example</a>
  </footer>
</template>
