<template>
  <view class="form-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">{{ todayText }}</text>
        <text class="mode-pill">详细回顾</text>
      </view>

      <view class="hero">
        <text class="eyebrow">填写颜色</text>
        <text class="title">把刚才想到的颜色留下。</text>
        <text class="desc">第一行是事件名称~，第二行是事件感受~。</text>
      </view>

      <view class="form-list">
        <view class="review-card best">
          <view class="card-head">
            <text class="card-title">最好的一件事</text>
            <view class="color-trigger" @tap="openColorPicker('best')">
              <text class="color-dot" :style="{ background: bestColor }"></text>
              <text class="color-trigger-text">取色</text>
            </view>
          </view>
          <input class="small-input" v-model="bestEvent" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
          <input class="small-input" v-model="bestFeeling" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
        </view>

        <view class="review-card worst">
          <view class="card-head">
            <text class="card-title">最坏的一件事</text>
            <view class="color-trigger" @tap="openColorPicker('worst')">
              <text class="color-dot" :style="{ background: worstColor }"></text>
              <text class="color-trigger-text">取色</text>
            </view>
          </view>
          <input class="small-input" v-model="worstEvent" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
          <input class="small-input" v-model="worstFeeling" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
        </view>

        <view class="review-card overall">
          <view class="card-head">
            <text class="card-title">今天整体</text>
            <view class="color-trigger" @tap="openColorPicker('overall')">
              <text class="color-dot" :style="{ background: overallColor }"></text>
              <text class="color-trigger-text">取色</text>
            </view>
          </view>
          <input class="small-input" v-model="overallEvent" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
          <input class="small-input" v-model="overallFeeling" placeholder="一个词或一句话" placeholder-class="input-placeholder" />
        </view>
      </view>

      <button class="primary-action" @tap="saveReview">保存今日颜色</button>
      <text class="bottom-note">不用写完整，只要留下今天最靠近你的颜色。</text>
    </view>

    <view v-if="showColorPicker" class="picker-mask" @tap="closeColorPicker">
      <view class="picker-panel" @tap.stop>
        <view class="picker-head">
          <view>
            <text class="picker-title">选择颜色</text>
            <text class="picker-subtitle">用 HSL 调出最接近直觉的颜色。</text>
          </view>
          <view class="picker-close" @tap="closeColorPicker">×</view>
        </view>

        <view class="picker-preview">
          <view class="picker-color" :style="{ background: draftColor }"></view>
          <view>
            <text class="picker-value">{{ draftLabel }}</text>
            <text class="picker-caption">{{ activeFieldLabel }}</text>
          </view>
        </view>

        <view class="shade-picker">
          <view v-for="family in shadeFamilies" :key="family.key" class="shade-family">
            <text class="family-name">{{ family.name }}</text>
            <view class="shade-options">
              <view
                v-for="shade in family.shades"
                :key="shade.label"
                class="shade-option"
                :class="{ active: draftColor === shade.value }"
                :style="{ background: shade.value }"
                @tap="selectShade(shade)"
              >
                <text class="shade-label">{{ shade.label }}</text>
              </view>
            </view>
          </view>
        </view>

        <button class="custom-color-button" @tap="openCustomPicker">自选颜色</button>

        <button class="picker-confirm" @tap="confirmColor">确认颜色</button>

        <view v-if="showCustomPicker" class="inner-picker">
          <view class="inner-head">
            <text class="inner-title">自选颜色</text>
            <text class="inner-close" @tap="closeCustomPicker">×</text>
          </view>
          <view class="picker-control">
            <view class="slider-line">
              <text class="slider-label">H 色相</text>
              <slider :value="draftH" min="0" max="360" block-size="22" activeColor="#79d4d9" backgroundColor="#d8d2c9" @changing="onHueChange" @change="onHueChange" />
              <text class="slider-value">{{ draftH }}°</text>
            </view>
            <view class="slider-line">
              <text class="slider-label">S 饱和</text>
              <slider :value="draftS" min="0" max="100" block-size="22" activeColor="#f2c75d" backgroundColor="#d8d2c9" @changing="onSatChange" @change="onSatChange" />
              <text class="slider-value">{{ draftS }}%</text>
            </view>
            <view class="slider-line">
              <text class="slider-label">L 明度</text>
              <slider :value="draftL" min="0" max="100" block-size="22" activeColor="#f2796f" backgroundColor="#d8d2c9" @changing="onLightChange" @change="onLightChange" />
              <text class="slider-value">{{ draftL }}%</text>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  name: 'DetailedReviewForm',
  data() {
    return {
      todayText: '6月8日 周一',
      bestColor: 'hsl(42, 82%, 64%)',
      worstColor: 'hsl(6, 78%, 62%)',
      overallColor: 'hsl(188, 54%, 67%)',
      bestEvent: '',
      bestFeeling: '',
      worstEvent: '',
      worstFeeling: '',
      overallEvent: '',
      overallFeeling: '',
      showColorPicker: false,
      showCustomPicker: false,
      activeField: '',
      draftH: 188,
      draftS: 54,
      draftL: 67,
      draftLabel: '青 · 原色',
      shadeFamilies: [
        { key: 'red', name: '红', shades: [
          { label: '亮', value: 'hsl(6, 78%, 75%)', h: 6, s: 78, l: 75, name: '红 · 亮色' },
          { label: '原', value: 'hsl(6, 78%, 62%)', h: 6, s: 78, l: 62, name: '红 · 原色' },
          { label: '暗', value: 'hsl(6, 48%, 42%)', h: 6, s: 48, l: 42, name: '红 · 暗色' }
        ] },
        { key: 'blue', name: '蓝', shades: [
          { label: '亮', value: 'hsl(210, 68%, 82%)', h: 210, s: 68, l: 82, name: '蓝 · 亮色' },
          { label: '原', value: 'hsl(210, 68%, 68%)', h: 210, s: 68, l: 68, name: '蓝 · 原色' },
          { label: '暗', value: 'hsl(210, 42%, 44%)', h: 210, s: 42, l: 44, name: '蓝 · 暗色' }
        ] },
        { key: 'yellow', name: '黄', shades: [
          { label: '亮', value: 'hsl(42, 86%, 78%)', h: 42, s: 86, l: 78, name: '黄 · 亮色' },
          { label: '原', value: 'hsl(42, 82%, 64%)', h: 42, s: 82, l: 64, name: '黄 · 原色' },
          { label: '暗', value: 'hsl(42, 62%, 42%)', h: 42, s: 62, l: 42, name: '黄 · 暗色' }
        ] },
        { key: 'green', name: '绿', shades: [
          { label: '亮', value: 'hsl(155, 42%, 72%)', h: 155, s: 42, l: 72, name: '绿 · 亮色' },
          { label: '原', value: 'hsl(155, 35%, 53%)', h: 155, s: 35, l: 53, name: '绿 · 原色' },
          { label: '暗', value: 'hsl(155, 36%, 34%)', h: 155, s: 36, l: 34, name: '绿 · 暗色' }
        ] },
        { key: 'purple', name: '紫', shades: [
          { label: '亮', value: 'hsl(260, 58%, 78%)', h: 260, s: 58, l: 78, name: '紫 · 亮色' },
          { label: '原', value: 'hsl(260, 50%, 64%)', h: 260, s: 50, l: 64, name: '紫 · 原色' },
          { label: '暗', value: 'hsl(260, 42%, 42%)', h: 260, s: 42, l: 42, name: '紫 · 暗色' }
        ] },
        { key: 'gray', name: '灰', shades: [
          { label: '亮', value: 'hsl(32, 12%, 82%)', h: 32, s: 12, l: 82, name: '灰 · 亮色' },
          { label: '原', value: 'hsl(32, 7%, 64%)', h: 32, s: 7, l: 64, name: '灰 · 原色' },
          { label: '暗', value: 'hsl(32, 6%, 40%)', h: 32, s: 6, l: 40, name: '灰 · 暗色' }
        ] }
      ]
    }
  },
  computed: {
    draftColor() {
      return `hsl(${this.draftH}, ${this.draftS}%, ${this.draftL}%)`
    },
    activeFieldLabel() {
      const labels = {
        best: '最好的一件事',
        worst: '最坏的一件事',
        overall: '今天整体'
      }
      return labels[this.activeField] || '当前颜色'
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
    openColorPicker(field) {
      this.activeField = field
      const color = field === 'best'
        ? this.bestColor
        : field === 'worst'
          ? this.worstColor
          : this.overallColor
      const parsed = this.parseHsl(color)
      this.setDraftColor(parsed.h, parsed.s, parsed.l)
      this.showColorPicker = true
    },
    closeColorPicker() {
      this.showColorPicker = false
      this.showCustomPicker = false
    },
    parseHsl(color) {
      const matched = color.match(/hsl\((\d+),\s*(\d+)%?,\s*(\d+)%?\)/)
      if (!matched) return { h: 188, s: 54, l: 67 }
      return {
        h: Number(matched[1]),
        s: Number(matched[2]),
        l: Number(matched[3])
      }
    },
    setDraftColor(h, s, l) {
      this.draftH = Number(h)
      this.draftS = Number(s)
      this.draftL = Number(l)
      this.draftLabel = `H ${this.draftH} / S ${this.draftS} / L ${this.draftL}`
    },
    selectShade(shade) {
      this.draftH = shade.h
      this.draftS = shade.s
      this.draftL = shade.l
      this.draftLabel = shade.name
    },
    openCustomPicker() {
      this.showCustomPicker = true
      this.draftLabel = `自选 H ${this.draftH} / S ${this.draftS} / L ${this.draftL}`
    },
    closeCustomPicker() {
      this.showCustomPicker = false
    },
    onHueChange(event) {
      this.draftH = event.detail.value
      this.draftLabel = `自选 H ${this.draftH} / S ${this.draftS} / L ${this.draftL}`
    },
    onSatChange(event) {
      this.draftS = event.detail.value
      this.draftLabel = `自选 H ${this.draftH} / S ${this.draftS} / L ${this.draftL}`
    },
    onLightChange(event) {
      this.draftL = event.detail.value
      this.draftLabel = `自选 H ${this.draftH} / S ${this.draftS} / L ${this.draftL}`
    },
    confirmColor() {
      if (this.activeField === 'best') {
        this.bestColor = this.draftColor
      } else if (this.activeField === 'worst') {
        this.worstColor = this.draftColor
      } else if (this.activeField === 'overall') {
        this.overallColor = this.draftColor
      }
      this.closeColorPicker()
    },
    saveReview() {
      uni.setStorageSync('detailedReviewDraft', {
        bestColor: this.bestColor,
        worstColor: this.worstColor,
        overallColor: this.overallColor,
        bestEvent: this.bestEvent,
        bestFeeling: this.bestFeeling,
        worstEvent: this.worstEvent,
        worstFeeling: this.worstFeeling,
        overallEvent: this.overallEvent,
        overallFeeling: this.overallFeeling
      })
      uni.showToast({
        title: '已保存',
        icon: 'none'
      })
      setTimeout(() => {
        uni.redirectTo({
          url: '/pages/mood-home/index'
        })
      }, 450)
    }
  }
}
</script>

<style scoped>
.form-page {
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
  margin-top: 54rpx;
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
  font-size: 50rpx;
  line-height: 1.18;
  font-weight: 900;
  letter-spacing: 0;
}

.desc {
  margin-top: 18rpx;
  color: #5f6f6e;
  font-size: 28rpx;
  line-height: 1.58;
}

.form-list {
  margin-top: 34rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.review-card {
  padding: 22rpx 24rpx;
  border: 1rpx solid rgba(255, 255, 255, 0.7);
  border-radius: 32rpx;
  display: flex;
  flex-direction: column;
  background: rgba(255, 253, 248, 0.78);
  backdrop-filter: blur(20rpx);
  box-shadow: 0 14rpx 34rpx rgba(43, 54, 56, 0.08);
}

.best {
  border-color: rgba(242, 199, 93, 0.36);
}

.worst {
  border-color: rgba(242, 121, 111, 0.28);
}

.overall {
  border-color: rgba(121, 212, 217, 0.34);
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
}

.card-title {
  color: #123f48;
  font-size: 31rpx;
  font-weight: 900;
}

.color-trigger {
  flex: 0 0 auto;
  height: 56rpx;
  padding: 0 18rpx;
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  gap: 10rpx;
  background: rgba(255, 253, 248, 0.88);
  border: 1rpx solid rgba(176, 218, 220, 0.5);
}

.color-dot {
  width: 26rpx;
  height: 26rpx;
  border-radius: 50%;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.18);
}

.color-trigger-text {
  color: #207e8d;
  font-size: 23rpx;
  font-weight: 800;
}

.small-input {
  height: 72rpx;
  margin-top: 16rpx;
  padding: 0 20rpx;
  border-radius: 22rpx;
  color: #123f48;
  font-size: 26rpx;
  line-height: 72rpx;
  background: rgba(255, 253, 248, 0.78);
  border: 1rpx solid rgba(176, 218, 220, 0.38);
}

.input-placeholder {
  color: rgba(95, 111, 110, 0.58);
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
  background: #123f48;
  font-size: 32rpx;
  font-weight: 900;
  box-shadow: 0 18rpx 36rpx rgba(18, 63, 72, 0.22);
}

.primary-action::after {
  border: 0;
}

.bottom-note {
  margin-top: 26rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}

.picker-mask {
  position: fixed;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
  z-index: 20;
  padding: 40rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(18, 34, 38, 0.22);
  backdrop-filter: blur(12rpx);
}

.picker-panel {
  width: 100%;
  padding: 34rpx;
  border-radius: 38rpx;
  background: rgba(255, 253, 248, 0.96);
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  box-shadow: 0 28rpx 80rpx rgba(18, 34, 38, 0.2);
}

.picker-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 24rpx;
}

.picker-title {
  color: #123f48;
  font-size: 34rpx;
  font-weight: 900;
}

.picker-subtitle {
  margin-top: 8rpx;
  display: block;
  color: #667575;
  font-size: 24rpx;
  line-height: 1.45;
}

.picker-close {
  flex: 0 0 auto;
  width: 56rpx;
  height: 56rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #5f6f6e;
  background: #f4eee5;
  font-size: 40rpx;
  line-height: 1;
}

.picker-preview {
  margin-top: 28rpx;
  padding: 22rpx;
  border-radius: 28rpx;
  display: flex;
  align-items: center;
  gap: 22rpx;
  background: rgba(233, 249, 250, 0.62);
}

.picker-color {
  width: 86rpx;
  height: 86rpx;
  border-radius: 50%;
  box-shadow: inset 0 0 0 2rpx rgba(18, 63, 72, 0.16);
}

.picker-value {
  display: block;
  color: #123f48;
  font-size: 28rpx;
  font-weight: 900;
}

.picker-caption {
  margin-top: 6rpx;
  display: block;
  color: #667575;
  font-size: 24rpx;
}

.shade-picker {
  margin-top: 26rpx;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.shade-family {
  display: grid;
  grid-template-columns: 54rpx 1fr;
  gap: 16rpx;
  align-items: center;
}

.family-name {
  color: #123f48;
  font-size: 25rpx;
  font-weight: 900;
}

.shade-options {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12rpx;
}

.shade-option {
  height: 58rpx;
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3rpx solid transparent;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.14);
}

.shade-option.active {
  border-color: #123f48;
}

.shade-label {
  color: rgba(18, 63, 72, 0.82);
  font-size: 21rpx;
  font-weight: 900;
}

.custom-color-button {
  height: 78rpx;
  margin-top: 24rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.52);
  border-radius: 28rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #207e8d;
  background: rgba(233, 249, 250, 0.64);
  font-size: 28rpx;
  font-weight: 900;
}

.custom-color-button::after {
  border: 0;
}

.inner-picker {
  margin-top: 26rpx;
  padding: 24rpx;
  border-radius: 30rpx;
  background: rgba(233, 249, 250, 0.72);
  border: 1rpx solid rgba(176, 218, 220, 0.5);
}

.inner-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
}

.inner-title {
  color: #123f48;
  font-size: 28rpx;
  font-weight: 900;
}

.inner-close {
  width: 44rpx;
  height: 44rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #5f6f6e;
  background: rgba(255, 253, 248, 0.82);
  font-size: 34rpx;
}

.picker-control {
  margin-top: 26rpx;
  display: flex;
  flex-direction: column;
  gap: 18rpx;
}

.slider-line {
  display: grid;
  grid-template-columns: 116rpx 1fr 72rpx;
  align-items: center;
  gap: 14rpx;
}

.slider-label {
  color: #123f48;
  font-size: 24rpx;
  font-weight: 800;
}

.slider-value {
  color: #5f6f6e;
  font-size: 23rpx;
  font-weight: 800;
  text-align: right;
}

.picker-confirm {
  height: 88rpx;
  margin-top: 28rpx;
  border: 0;
  border-radius: 30rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fffdf8;
  background: #123f48;
  font-size: 30rpx;
  font-weight: 900;
}

.picker-confirm::after {
  border: 0;
}
</style>
