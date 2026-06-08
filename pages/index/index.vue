<template>
  <view class="home-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">{{ todayText }}</text>
        <text class="mode-pill">生活色谱</text>
      </view>

      <view class="hero">
        <text class="eyebrow">开始之前</text>
        <text class="title">今天的你，想用颜色看见自己吗？</text>
        <text class="desc">你可以使用情绪觉察，让颜色参与记录；也可以先用普通生活小记。</text>
      </view>

      <view class="ghost-zone">
        <view class="soft-orb orb-positive"></view>
        <view class="soft-orb orb-negative"></view>
        <view class="ghost" aria-hidden="true">
          <view class="ghost-tail"></view>
          <view class="ghost-body"></view>
          <view class="ghost-face">
            <view class="eye eye-left"></view>
            <view class="eye eye-right"></view>
            <view class="mouth"></view>
          </view>
        </view>
      </view>

      <view class="choice-list">
        <button class="choice-card emotion" @tap="useEmotion">
          <view class="choice-copy">
            <text class="choice-title">使用情绪觉察</text>
            <text class="choice-desc">先建立你的生活色盘，再进入每日颜色记录。</text>
          </view>
          <text class="choice-mark">推荐</text>
        </button>

        <button class="choice-card plain" @tap="skipEmotion">
          <view class="choice-copy">
            <text class="choice-title">不使用情绪觉察</text>
            <text class="choice-desc">只做普通生活小记和日程，不记录颜色。</text>
          </view>
          <text class="choice-mark quiet">普通</text>
        </button>
      </view>

      <text class="bottom-note">这个选择之后也可以更改。今天先选一种轻一点的开始方式。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'ModeSelectHome',
  data() {
    return {
      todayText: '6月8日 周一'
    }
  },
  onLoad() {
    this.todayText = this.formatToday()
  },
  methods: {
    formatToday() {
      const date = new Date()
      const weekdays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
      return `${date.getMonth() + 1}月${date.getDate()}日 ${weekdays[date.getDay()]}`
    },
    useEmotion() {
      uni.navigateTo({
        url: '/pages/color-reading/index'
      })
    },
    skipEmotion() {
      uni.showToast({
        title: '普通小记稍后接入',
        icon: 'none'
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
  background: linear-gradient(180deg, #e9f9fa 0%, #fff8ef 100%);
}

.color-river {
  position: absolute;
  left: -20%;
  top: -12%;
  width: 140%;
  height: 42vh;
  filter: blur(38rpx);
  opacity: 0.82;
  transform: rotate(-8deg);
}

.river-layer {
  position: absolute;
  left: 0;
  width: 180%;
  height: 150rpx;
  border-radius: 999rpx;
  animation: colorFlow 12s ease-in-out infinite;
}

.river-one {
  top: 40rpx;
  background: linear-gradient(90deg, #79d4d9, #82b8ec, #f2c75d, #79d4d9);
}

.river-two {
  top: 150rpx;
  background: linear-gradient(90deg, #f2c75d, #f2796f, #9b80d9, #f2c75d);
  animation-duration: 15s;
  animation-delay: -3s;
  opacity: 0.68;
}

.river-three {
  top: 250rpx;
  background: linear-gradient(90deg, #63bd9d, #79d4d9, #f6a799, #63bd9d);
  animation-duration: 18s;
  animation-delay: -7s;
  opacity: 0.54;
}

@keyframes colorFlow {
  0%,
  100% {
    transform: translateX(-18%);
  }
  50% {
    transform: translateX(2%);
  }
}

.page-content {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  padding: 88rpx 40rpx 52rpx;
  display: flex;
  flex-direction: column;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
}

.date-text {
  color: #207e8d;
  font-size: 28rpx;
  font-weight: 700;
}

.mode-pill {
  height: 58rpx;
  padding: 0 20rpx;
  border: 1rpx solid rgba(255, 255, 255, 0.7);
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  color: #5f7778;
  background: rgba(255, 253, 248, 0.48);
  backdrop-filter: blur(20rpx);
  font-size: 23rpx;
}

.hero {
  margin-top: 72rpx;
  display: flex;
  flex-direction: column;
}

.eyebrow {
  color: #207e8d;
  font-size: 26rpx;
  font-weight: 800;
}

.title {
  margin-top: 18rpx;
  color: #123f48;
  font-size: 54rpx;
  line-height: 1.18;
  font-weight: 900;
  letter-spacing: 0;
}

.desc {
  margin-top: 22rpx;
  color: #5f6f6e;
  font-size: 29rpx;
  line-height: 1.65;
}

.ghost-zone {
  height: 300rpx;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.soft-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(34rpx);
  opacity: 0.56;
}

.orb-positive {
  width: 190rpx;
  height: 190rpx;
  left: 112rpx;
  top: 34rpx;
  background: #f2c75d;
}

.orb-negative {
  width: 210rpx;
  height: 210rpx;
  right: 88rpx;
  bottom: 24rpx;
  background: #f2796f;
}

.ghost {
  width: 188rpx;
  height: 160rpx;
  position: relative;
  animation: ghostBob 4.6s ease-in-out infinite;
}

@keyframes ghostBob {
  0%,
  100% {
    transform: translateY(8rpx);
  }
  50% {
    transform: translateY(-8rpx);
  }
}

.ghost-body {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 148rpx;
  height: 148rpx;
  border-radius: 74rpx 74rpx 38rpx 38rpx;
  background: linear-gradient(145deg, #a6ecf1, #75cbd5);
  border: 3rpx solid rgba(18, 63, 72, 0.2);
  box-shadow: 0 22rpx 48rpx rgba(80, 176, 190, 0.22);
}

.ghost-tail {
  position: absolute;
  right: 0;
  bottom: 0;
  width: 92rpx;
  height: 62rpx;
  background: linear-gradient(145deg, #a6ecf1, #75cbd5);
  clip-path: polygon(0 0, 100% 100%, 0 100%);
}

.ghost-face {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 148rpx;
  height: 148rpx;
}

.eye {
  position: absolute;
  top: 62rpx;
  width: 12rpx;
  height: 22rpx;
  border-radius: 999rpx;
  background: #25221f;
}

.eye-left {
  left: 44rpx;
}

.eye-right {
  left: 94rpx;
}

.mouth {
  position: absolute;
  left: 50%;
  top: 98rpx;
  width: 38rpx;
  height: 22rpx;
  transform: translateX(-50%);
  border: 4rpx solid #25221f;
  border-top: 0;
  border-radius: 0 0 999rpx 999rpx;
  background: rgba(255, 253, 248, 0.66);
}

.choice-list {
  display: flex;
  flex-direction: column;
  gap: 22rpx;
}

.choice-card {
  min-height: 144rpx;
  padding: 26rpx 28rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 34rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
  text-align: left;
  background: rgba(255, 253, 248, 0.84);
  backdrop-filter: blur(24rpx);
  box-shadow: 0 18rpx 42rpx rgba(43, 54, 56, 0.1);
}

.choice-card::after {
  border: 0;
}

.choice-copy {
  display: flex;
  flex-direction: column;
}

.choice-title {
  color: #123f48;
  font-size: 34rpx;
  font-weight: 900;
}

.choice-desc {
  margin-top: 8rpx;
  color: #667575;
  font-size: 26rpx;
  line-height: 1.45;
}

.choice-mark {
  min-width: 92rpx;
  height: 52rpx;
  padding: 0 18rpx;
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #207e8d;
  font-size: 24rpx;
  font-weight: 800;
  background: rgba(121, 212, 217, 0.18);
}

.choice-mark.quiet {
  color: #736c65;
  background: rgba(125, 116, 107, 0.12);
}

.bottom-note {
  margin-top: 34rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}
</style>
