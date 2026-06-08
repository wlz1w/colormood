<template>
  <view class="reading-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">色彩读取</text>
        <text class="mode-pill">建立生活色盘</text>
      </view>

      <view class="hero">
        <text class="eyebrow">选择读取方式</text>
        <text class="title">你想从哪里开始理解颜色？</text>
        <text class="desc">三种方式都可以生成专属色彩模型，只是入口不同。</text>
      </view>

      <view class="reading-list">
        <button class="reading-card event-first" @tap="chooseMethod('event')">
          <view class="card-icon">
            <text class="icon-dot red"></text>
            <text class="icon-dot blue"></text>
            <text class="icon-dot yellow"></text>
          </view>
          <view class="card-copy">
            <text class="card-title">事件到颜色</text>
            <text class="card-desc">先看事件类型，再为它选择任意颜色。</text>
          </view>
          <text class="card-mark">方式 1</text>
        </button>

        <button class="reading-card color-first" @tap="chooseMethod('color')">
          <view class="card-icon palette-icon">
            <text class="icon-dot cyan"></text>
            <text class="icon-dot green"></text>
            <text class="icon-dot purple"></text>
          </view>
          <view class="card-copy">
            <text class="card-title">颜色到事件</text>
            <text class="card-desc">先看颜色注释，再联想 2-3 件生活事情。</text>
          </view>
          <text class="card-mark">方式 2</text>
        </button>

        <button class="reading-card free-first" @tap="chooseMethod('free')">
          <view class="card-icon soft-icon">
            <text class="icon-ring"></text>
          </view>
          <view class="card-copy">
            <text class="card-title">无预设觉察</text>
            <text class="card-desc">先体验，不定义颜色，系统之后再分析。</text>
          </view>
          <text class="card-mark">方式 3</text>
        </button>
      </view>

      <button class="secondary-action" @tap="goReview">先跳过，进入今日回顾</button>
      <text class="bottom-note">读取方式之后可以重选。颜色含义始终以你的感受为准。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'ColorReadingChoice',
  methods: {
    chooseMethod(method) {
      uni.setStorageSync('colorReadingMethod', method)
      const routes = {
        event: '/pages/color-reading/event-to-color',
        color: '/pages/color-reading/color-to-event',
        free: '/pages/color-reading/ready?mode=free'
      }
      uni.navigateTo({
        url: routes[method]
      })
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
.reading-page {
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

.reading-list {
  margin-top: 56rpx;
  display: flex;
  flex-direction: column;
  gap: 22rpx;
}

.reading-card {
  min-height: 158rpx;
  padding: 24rpx 26rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 34rpx;
  display: grid;
  grid-template-columns: 92rpx 1fr auto;
  gap: 20rpx;
  align-items: center;
  text-align: left;
  background: rgba(255, 253, 248, 0.84);
  backdrop-filter: blur(24rpx);
  box-shadow: 0 18rpx 42rpx rgba(43, 54, 56, 0.1);
}

.reading-card::after {
  border: 0;
}

.card-icon {
  width: 82rpx;
  height: 82rpx;
  border-radius: 28rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(233, 249, 250, 0.72);
  position: relative;
}

.icon-dot {
  width: 26rpx;
  height: 26rpx;
  border-radius: 50%;
  margin-left: -8rpx;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.12);
}

.icon-dot:first-child {
  margin-left: 0;
}

.red {
  background: #f2796f;
}

.blue {
  background: #82b8ec;
}

.yellow {
  background: #f2c75d;
}

.cyan {
  background: #79d4d9;
}

.green {
  background: #63bd9d;
}

.purple {
  background: #9b80d9;
}

.icon-ring {
  width: 46rpx;
  height: 46rpx;
  border-radius: 50%;
  border: 8rpx solid #79d4d9;
  box-shadow: 0 0 28rpx rgba(121, 212, 217, 0.38);
}

.card-copy {
  display: flex;
  flex-direction: column;
}

.card-title {
  color: #123f48;
  font-size: 32rpx;
  font-weight: 900;
}

.card-desc {
  margin-top: 8rpx;
  color: #667575;
  font-size: 25rpx;
  line-height: 1.45;
}

.card-mark {
  min-width: 86rpx;
  height: 50rpx;
  padding: 0 14rpx;
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #207e8d;
  font-size: 22rpx;
  font-weight: 800;
  background: rgba(121, 212, 217, 0.18);
}

.secondary-action {
  height: 92rpx;
  margin-top: 34rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.52);
  border-radius: 30rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #207e8d;
  background: rgba(255, 253, 248, 0.72);
  font-size: 28rpx;
  font-weight: 900;
}

.secondary-action::after {
  border: 0;
}

.bottom-note {
  margin-top: 28rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}
</style>
