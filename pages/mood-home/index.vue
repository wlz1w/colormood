<template>
  <view class="home-page" :style="pageStyle">
    <view class="soft-orb orb-positive" :style="positiveOrbStyle"></view>
    <view class="soft-orb orb-negative" :style="negativeOrbStyle"></view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">{{ todayText }}</text>
        <view class="round-action">
          <text class="round-dot"></text>
        </view>
      </view>

      <view class="hero-copy">
        <text class="title" :style="{ color: overallDeep }">今天是什么颜色？</text>
        <text class="desc" :style="{ color: overallDeep }">
          主页跟随每日整体颜色变化，正负事件会变成两个柔焦光圈。
        </text>
      </view>

      <view class="ghost-wrap">
        <view class="ghost-shadow"></view>
        <view class="ghost-tail" :style="ghostStyle"></view>
        <view class="ghost-body" :style="ghostStyle">
          <view class="eye eye-left"></view>
          <view class="eye eye-right"></view>
          <view class="mouth"></view>
        </view>
      </view>

      <view class="info-card">
        <text class="card-title" :style="{ color: overallDeep }">今日主色</text>
        <text class="card-desc">
          整体颜色决定主页基调和小幽灵身体颜色；两个辅色会变成情绪来源的光。
        </text>
        <view class="color-dots">
          <text class="color-dot" :style="{ background: overallColor }"></text>
          <text class="color-dot" :style="{ background: positiveColor }"></text>
          <text class="color-dot" :style="{ background: negativeColor }"></text>
        </view>
      </view>

      <button class="primary-action" :style="buttonStyle" @tap="goReview">
        重新记录今日颜色
      </button>

      <view class="bottom-nav">
        <view class="nav-item active">
          <text class="nav-dot" :style="{ background: overallColor }"></text>
          <text class="nav-text" :style="{ color: overallDeep }">今日</text>
        </view>
        <view class="nav-item">
          <text class="nav-dot" :style="{ background: positiveColor }"></text>
          <text class="nav-text">幽灵</text>
        </view>
        <view class="nav-item">
          <text class="nav-dot" :style="{ background: negativeColor }"></text>
          <text class="nav-text">日程</text>
        </view>
        <view class="nav-item">
          <text class="nav-dot muted"></text>
          <text class="nav-text">复盘</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  name: 'MoodHome',
  data() {
    return {
      todayText: '',
      overallColor: 'hsl(188, 54%, 67%)',
      positiveColor: 'hsl(42, 82%, 64%)',
      negativeColor: 'hsl(6, 78%, 62%)'
    }
  },
  computed: {
    pageStyle() {
      return {
        background: `
          radial-gradient(circle at 24% 34%, ${this.toHsla(this.positiveColor, 0.44, 75)} 0%, ${this.toHsla(this.positiveColor, 0, 82)} 33%),
          radial-gradient(circle at 82% 48%, ${this.toHsla(this.negativeColor, 0.46, 72)} 0%, ${this.toHsla(this.negativeColor, 0, 82)} 35%),
          linear-gradient(160deg, ${this.toHsla(this.overallColor, 0.46, 90)} 0%, #fffdf8 100%)
        `
      }
    },
    positiveOrbStyle() {
      return {
        background: this.toHsla(this.positiveColor, 0.68, 68)
      }
    },
    negativeOrbStyle() {
      return {
        background: this.toHsla(this.negativeColor, 0.6, 66)
      }
    },
    ghostStyle() {
      return {
        background: this.overallColor
      }
    },
    buttonStyle() {
      return {
        background: this.overallDeep,
        boxShadow: `0 18rpx 36rpx ${this.toHsla(this.overallColor, 0.28, 36)}`
      }
    },
    overallDeep() {
      const color = this.parseHsl(this.overallColor)
      return `hsl(${color.h}, ${Math.max(color.s - 8, 28)}%, 34%)`
    }
  },
  onLoad() {
    this.todayText = this.formatToday()
  },
  onShow() {
    this.loadMoodColors()
  },
  methods: {
    loadMoodColors() {
      const draft = uni.getStorageSync('detailedReviewDraft') || {}
      this.overallColor = draft.overallColor || this.overallColor
      this.positiveColor = draft.bestColor || this.positiveColor
      this.negativeColor = draft.worstColor || this.negativeColor
    },
    formatToday() {
      const date = new Date()
      const weekdays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
      return `${date.getMonth() + 1}月${date.getDate()}日 ${weekdays[date.getDay()]}`
    },
    parseHsl(color) {
      const matched = String(color).match(/hsl\((\d+),\s*(\d+)%?,\s*(\d+)%?\)/)
      if (!matched) return { h: 188, s: 54, l: 67 }
      return {
        h: Number(matched[1]),
        s: Number(matched[2]),
        l: Number(matched[3])
      }
    },
    toHsla(color, alpha, lightOverride) {
      const parsed = this.parseHsl(color)
      const light = typeof lightOverride === 'number' ? lightOverride : parsed.l
      return `hsla(${parsed.h}, ${parsed.s}%, ${light}%, ${alpha})`
    },
    goReview() {
      uni.navigateTo({
        url: '/pages/daily-review/detail'
      })
    }
  }
}
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  position: relative;
  overflow: hidden;
}

.soft-orb {
  position: absolute;
  width: 340rpx;
  height: 340rpx;
  border-radius: 50%;
  filter: blur(48rpx);
  opacity: 0.62;
  animation: floatOrb 8s ease-in-out infinite;
}

.orb-positive {
  left: 40rpx;
  top: 250rpx;
}

.orb-negative {
  right: -80rpx;
  top: 520rpx;
  animation-delay: -3s;
}

@keyframes floatOrb {
  0%,
  100% {
    transform: translate3d(0, 0, 0) scale(1);
  }
  50% {
    transform: translate3d(18rpx, -22rpx, 0) scale(1.06);
  }
}

.page-content {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  padding: 92rpx 42rpx 44rpx;
  display: flex;
  flex-direction: column;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.date-text {
  font-size: 28rpx;
  font-weight: 800;
}

.round-action {
  width: 70rpx;
  height: 70rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 253, 248, 0.46);
  border: 1rpx solid rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(18rpx);
}

.round-dot {
  width: 12rpx;
  height: 12rpx;
  border-radius: 50%;
  border: 3rpx solid currentColor;
}

.hero-copy {
  margin-top: 76rpx;
  display: flex;
  flex-direction: column;
}

.title {
  font-size: 54rpx;
  line-height: 1.16;
  font-weight: 900;
  letter-spacing: 0;
}

.desc {
  margin-top: 22rpx;
  max-width: 540rpx;
  font-size: 27rpx;
  line-height: 1.62;
  font-weight: 700;
  opacity: 0.86;
}

.ghost-wrap {
  position: relative;
  width: 310rpx;
  height: 260rpx;
  margin: 126rpx auto 60rpx;
}

.ghost-shadow {
  position: absolute;
  left: 56rpx;
  bottom: -18rpx;
  width: 190rpx;
  height: 42rpx;
  border-radius: 50%;
  background: rgba(18, 63, 72, 0.18);
  filter: blur(18rpx);
}

.ghost-body {
  position: absolute;
  left: 34rpx;
  bottom: 20rpx;
  width: 206rpx;
  height: 190rpx;
  border-radius: 104rpx 104rpx 54rpx 54rpx;
  box-shadow: inset 0 0 0 2rpx rgba(18, 63, 72, 0.1);
}

.ghost-tail {
  position: absolute;
  right: 18rpx;
  bottom: 20rpx;
  width: 106rpx;
  height: 78rpx;
  clip-path: polygon(0 0, 100% 100%, 0 100%);
  box-shadow: inset 0 0 0 2rpx rgba(18, 63, 72, 0.1);
}

.eye {
  position: absolute;
  top: 86rpx;
  width: 20rpx;
  height: 36rpx;
  border-radius: 999rpx;
  background: #1f2526;
}

.eye-left {
  left: 78rpx;
}

.eye-right {
  right: 68rpx;
}

.mouth {
  position: absolute;
  left: 92rpx;
  top: 128rpx;
  width: 54rpx;
  height: 30rpx;
  border: 6rpx solid #1f2526;
  border-top: 0;
  border-radius: 0 0 44rpx 44rpx;
  background: rgba(255, 253, 248, 0.7);
}

.info-card {
  padding: 30rpx 34rpx;
  border-radius: 34rpx;
  display: flex;
  flex-direction: column;
  background: rgba(255, 253, 248, 0.72);
  border: 1rpx solid rgba(255, 255, 255, 0.74);
  backdrop-filter: blur(22rpx);
  box-shadow: 0 18rpx 46rpx rgba(43, 54, 56, 0.08);
}

.card-title {
  font-size: 31rpx;
  font-weight: 900;
}

.card-desc {
  margin-top: 14rpx;
  color: #5f6f6e;
  font-size: 25rpx;
  line-height: 1.55;
}

.color-dots {
  margin-top: 22rpx;
  display: flex;
  align-items: center;
  gap: 14rpx;
}

.color-dot {
  width: 38rpx;
  height: 38rpx;
  border-radius: 50%;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.12);
}

.primary-action {
  height: 104rpx;
  margin-top: 30rpx;
  border: 0;
  border-radius: 34rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fffdf8;
  font-size: 32rpx;
  font-weight: 900;
}

.primary-action::after {
  border: 0;
}

.bottom-nav {
  margin-top: auto;
  padding-top: 42rpx;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16rpx;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10rpx;
}

.nav-dot {
  width: 40rpx;
  height: 40rpx;
  border-radius: 50%;
  opacity: 0.84;
}

.nav-dot.muted {
  background: #b9b4ad;
}

.nav-text {
  color: #6d7775;
  font-size: 23rpx;
  font-weight: 800;
}
</style>
