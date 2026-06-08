<template>
  <view class="ready-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">色彩读取完成</text>
        <text class="mode-pill">每日评估</text>
      </view>

      <view class="hero">
        <text class="eyebrow">下一步</text>
        <text class="title">接下来，会用更细的颜色描述今天。</text>
        <text class="desc">每日评估不只选色系，还会在每个色系中选择原色、亮色或暗色。</text>
      </view>

      <view class="palette-card">
        <text class="palette-title">每日色板</text>
        <view class="palette-grid">
          <view v-for="group in shadeGroups" :key="group.name" class="shade-row">
            <text class="shade-name">{{ group.name }}</text>
            <view class="shade-dots">
              <text v-for="color in group.colors" :key="color" class="shade-dot" :style="{ background: color }"></text>
            </view>
          </view>
        </view>
      </view>

      <button class="primary-action" @tap="goReview">进入每日评估</button>
      <text class="bottom-note">粗读帮助建立模型，细读帮助记录今天。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'ReadingReady',
  data() {
    return {
      shadeGroups: [
        { name: '红', colors: ['#f6a19a', '#f2796f', '#b94a44'] },
        { name: '蓝', colors: ['#b9d7f4', '#82b8ec', '#477cae'] },
        { name: '黄', colors: ['#f8dfa0', '#f2c75d', '#b68a24'] },
        { name: '绿', colors: ['#9fd7bf', '#63bd9d', '#347d63'] },
        { name: '紫', colors: ['#c7b4eb', '#9b80d9', '#6648a9'] },
        { name: '灰', colors: ['#d6d1ca', '#a9a39b', '#69635d'] }
      ]
    }
  },
  methods: {
    goReview() {
      uni.navigateTo({
        url: '/pages/daily-review/detail'
      })
    }
  }
}
</script>

<style scoped>
.ready-page {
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

.river-one { top: 40rpx; background: linear-gradient(90deg, #79d4d9, #82b8ec, #f2c75d, #79d4d9); }
.river-two { top: 150rpx; background: linear-gradient(90deg, #f2c75d, #f2796f, #9b80d9, #f2c75d); animation-duration: 15s; animation-delay: -3s; opacity: 0.68; }
.river-three { top: 250rpx; background: linear-gradient(90deg, #63bd9d, #79d4d9, #f6a799, #63bd9d); animation-duration: 18s; animation-delay: -7s; opacity: 0.54; }

@keyframes colorFlow {
  0%, 100% { transform: translateX(-18%); }
  50% { transform: translateX(2%); }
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
}

.desc {
  margin-top: 22rpx;
  color: #5f6f6e;
  font-size: 29rpx;
  line-height: 1.65;
}

.palette-card {
  margin-top: 58rpx;
  padding: 28rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 34rpx;
  background: rgba(255, 253, 248, 0.82);
  backdrop-filter: blur(24rpx);
  box-shadow: 0 18rpx 42rpx rgba(43, 54, 56, 0.1);
}

.palette-title {
  color: #123f48;
  font-size: 32rpx;
  font-weight: 900;
}

.palette-grid {
  margin-top: 24rpx;
  display: flex;
  flex-direction: column;
  gap: 18rpx;
}

.shade-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.shade-name {
  color: #5f6f6e;
  font-size: 26rpx;
  font-weight: 800;
}

.shade-dots {
  display: flex;
  gap: 14rpx;
}

.shade-dot {
  width: 48rpx;
  height: 48rpx;
  border-radius: 50%;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.14);
}

.primary-action {
  height: 104rpx;
  margin-top: 42rpx;
  border: 0;
  border-radius: 34rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fffdf8;
  background: #123f48;
  font-size: 32rpx;
  font-weight: 900;
  box-shadow: 0 18rpx 36rpx rgba(18, 63, 72, 0.22);
}

.primary-action::after { border: 0; }

.bottom-note {
  margin-top: 28rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}
</style>
