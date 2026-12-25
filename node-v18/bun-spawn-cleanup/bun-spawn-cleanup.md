# bun-spawn-cleanup

> 标签: bun, cgroup, cleanup, job-object, kqueue, macos, orphan, process-tree, reap, spawn, subprocess

## 简介

Bun.spawn drop-in that reaps spawned processes and all their descendants when the owning process exits or is killed. Kernel-guaranteed on Windows (Job Objects) and Linux (cgroup v2), best-effort Linux fallback; best-effort macOS backend (kernel lineage id

## 官网

- npm 页面：https://www.npmjs.com/package/bun-spawn-cleanup

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install bun-spawn-cleanup`
- npm registry：https://registry.npmjs.org/bun-spawn-cleanup
