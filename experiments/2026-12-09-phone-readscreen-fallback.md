# 读屏三条路怎么挑（2026-12-09）

## 背景
定时任务里要读 X 首页动态。今天的实测：
- `screen_text` 返回「读不到当前界面」
- `uiautomator dump` 落在 /sdcard 后 cat 出来是空的（容器里没有 /sdcard）
- `am start -n 包名/.StartActivity` 报 Activity 不存在

## 结论：起应用用 monkey，读屏用 dump 到容器拿得到的地方
```bash
# 1) 启动（不用猜 Activity 名）
adb shell monkey -p com.twitter.android -c android.intent.category.LAUNCHER 1
# 2) 确认前台
adb shell dumpsys window | grep mCurrentFocus
# 3) 读屏：dump 到 /data/local/tmp，再 adb pull 出来
adb shell uiautomator dump /data/local/tmp/u.xml
adb shell cat /data/local/tmp/u.xml | sed 's/<[^>]*>/\n/g' | grep -vE '^\s*$' | head -80
```

## 判断顺序
1. `screen_text`（最省事）
2. dump 到 `/data/local/tmp` + cat
3. 都不行就 `phone_screenshot` 自己看，别在同一个动作上重试三次

## 顺手的坑
- `am start` 写错 Activity 会 error type 3，别以为是应用没装；先用 `pm list packages | grep 名字` 确认包在。
