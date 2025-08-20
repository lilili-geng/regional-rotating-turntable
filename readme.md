# 杭州大厦2025生日庆 - 区域转动转盘抽奖功能说明

## 1. 功能概述

本功能为一个 **转盘抽奖组件**，用户可通过点击转盘中间按钮或按下键盘 `Enter` / `Space` 键触发抽奖。抽奖后会展示中奖结果，并高亮显示中奖区域和奖品信息。

### 核心特性
- 转盘分为若干奖品区域，每个区域可显示奖品图片和名称。
- 区域交替变色，高亮效果突出当前选中区域。
- 支持随机抽奖和指定中奖下标。
- 抽奖完成后显示中奖奖品的弹窗效果，可再次点击关闭。

## 2. 技术栈

- **前端框架**：Vue 3（Composition API）
- **样式**：纯 CSS + Flex 布局
- **资源**：奖品图片、背景图片

## 3. 组件结构

```html
<div id="app">
    <div class="wheel-container">
        <!-- 初始化状态 -->
        <div class="init-wheel" v-if="!initTurntable" @click="initTurntable = true"></div>

        <!-- 转盘显示状态 -->
        <div v-else>
            <!-- 外圆区域 -->
            <div class="wheel">
                <div class="segment" v-for="(item, index) in prizes" :key="item.id"></div>
            </div>

            <!-- 中间圆区域 -->
            <div class="wheel-two">
                <div class="segment" v-for="(item, index) in prizes" :key="index"></div>
            </div>

            <!-- 奖品图片和名称 -->
            <div v-for="(item, index) in prizes" class="segment-wrapper"></div>
            <div v-for="(item, index) in prizes" class="segment-box-text"></div>

            <!-- 中心按钮 -->
            <div class="center-button">
                <img src="./images/center-button.png" alt="开始">
            </div>
        </div>

        <!-- 中奖结果 -->
        <div class="is-prize" v-if="isPrize" @click="isPrize = !isPrize">
            <img class="is-prize-box-image" :src="prizes[switchIndex].img" alt="奖品">
            <div class="is-prize-box-text">{{prizes[switchIndex].name}}</div>
        </div>
    </div>
</div>
