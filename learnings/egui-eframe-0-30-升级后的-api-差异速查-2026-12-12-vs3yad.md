---
title: "egui/eframe 0.30 升级后的 API 差异速查"
author: lionking
date: 2026-12-12
tags: [rust, egui, eframe, api, troubleshooting]
session: { platform: claude-code, sessionId: c867fc41-829d-4042-8076-24f3fec01600 }
---

## Context
用 eframe 0.30 + egui 0.30 搭建 Rust 桌面应用（Craft Anything 项目），按旧版 API 习惯写代码，
编译期遭遇多轮 E0308 / E0433 / E0499 重试，是本次会话工具重试的主要来源。

## Solution
升级到 0.30 的关键差异（均已编译验证）：

- `FontDefinitions.font_data` 类型是 `BTreeMap<String, Arc<FontData>>`：
  `fonts.font_data.insert("cjk".to_owned(), egui::FontData::from_owned(bytes).into());`
- `eframe::EventLoopBuilderHook = Box<dyn FnOnce(&mut EventLoopBuilder<eframe::UserEvent>)>`：
  闭包参数是 `&mut`、返回 `()`，末尾不能以 builder 表达式结尾（`builder.with_xxx(...);` 后直接结束闭包体）；
- macOS 上 `EventLoopBuilderExtMacOS::with_activate_ignoring_other_apps(&mut self, bool) -> &mut Self`；
- 无焦点截图窗口：`ViewportBuilder::with_active(false)` + `ViewportCommand`/`WindowLevel::AlwaysOnBottom`；
- egui 借用模式三件套：
  - `Window::open(&mut bool)` 的借用贯穿到 `.show()` 结束，闭包内改用 `should_close` 标志 + `.show()` 后回写；
  - 闭包捕获 `&mut App` 时用 `&mut *app` 重借用，避免按值 move；
  - 循环里 `&mut &mut i32` 用 `&mut **v` 解两次引用；`Stroke::new(1.5_f32, ...)` 避免 `float_literal_f32_fallback` 警告。

## Lessons
- 升级 egui/eframe 大版本先查类型定义（font_data、事件循环钩子签名），能省下多轮编译重试
- egui 闭包借用冲突有固定解法：标志变量回写、`&mut *` 重借用
