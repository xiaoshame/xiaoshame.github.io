---
title : "用大模型编写iOS快捷指令-取件码" 
date : "2026-12-07T16:40:21+08:00" 
lastmod : "2026-12-07T16:40:21+08:00" 
tags : ["快捷指令","iOS","自动化"] 
categories : ["技术"]
draft : false
featuredImage : /images/posts/ios/shortcuts/featuredImage.jpg
summary : '介绍如何用大模型生成 iOS 快捷指令、签名并导入，并将信息显示在系统通知里'
---

## 背景
快捷指令是一个很实用的APP,平时我都是从网上下载编写好的指令。因为编写的门槛，一直没有自己开发过指令，现在有了大模型，编写的门槛急剧降低，难点不再是流程的编排，而是实现功能的思路。

## 案例-快递短信监控

### 第一步：思考方案
```text
【菜鸟驿站】请20:00前到站凭“1-1-0078”到XX站点领取您的申通*XX包裹，地址：XXX。

【申通快递】凭1-3-2225到XX门前取尾号8111包裹
```
1. 查看短信里面常见的快递短信，统计规律，可以发现一般会包含驿站/快递等关键词,快递码一般格式是X-X-XXXX。
2. 思考触发方式，一般有打开特定APP，特定时间，特定操作。快捷指令自动化中提供了监控信息命中关键词触发指定指令的功能，这个模式正好符合我的需求，不用打开短信APP，也不用指定时间扫描。
3. 触发方式选好后，快捷指令功能就比较单一了，从短信中提取X-X-XXXX信息，如果存在多个取货地点，取货地点也是提取的信息之一。然后就是考虑如何提醒获取的信息，比较简单的方式就是弹一条系统通知。

### 第二步：大模型编写指令
我们告诉大模型，编写一个iOS快捷指令
```text
请生成一个名为「取件码提取」的 iOS 快捷指令，输出为可供签名的 .shortcut 文件。指令接收自动化传入的短信正文，提取 X-X-XXXX 格式的取件码，以及短信中明确写出的取件地点。找到取件码后发送系统通知；如果没有提取到地点，通知只显示取件码。
```
### 第三步：签名
```python
#!/usr/bin/env python3
"""iOS Shortcut Signer - via HubSign API (RoutineHub)"""
import plistlib, json, sys, os
from urllib.request import Request, urlopen

HUBSIGN_URL = "https://hubsign.routinehub.services/sign"
HEADERS = {
    "Content-Type": "application/json",
    "User-Agent": "cherri/1.0",
    "Origin": "https://routinehub.co",
    "Referer": "https://routinehub.co/",
}

def build_shortcut(name, actions, icon_color=4282601983, icon_glyph=61440):
    """Build a shortcut plist from a list of action dicts"""
    return {
        "WFWorkflowClientVersion": "3107.0.8.2",
        "WFWorkflowClientRelease": "22.1",
        "WFWorkflowMinimumClientVersion": 900,
        "WFWorkflowTypes": ["NCWidget", "WatchKit"],
        "WFWorkflowIcon": {
            "WFWorkflowIconStartColor": icon_color,
            "WFWorkflowIconGlyphNumber": icon_glyph,
        },
        "WFWorkflowImportQuestions": [],
        "WFWorkflowInputContentItemClasses": ["WFAppStoreAppContentItem"],
        "WFWorkflowActions": actions,
    }

def sign(shortcut_plist, name="Untitled"):
    """Sign a shortcut plist via HubSign, returns signed binary"""
    xml = plistlib.dumps(shortcut_plist, fmt=plistlib.FMT_XML).decode()
    payload = json.dumps({"shortcutName": name, "shortcut": xml}).encode()
    req = Request(HUBSIGN_URL, data=payload, headers=HEADERS, method="POST")
    with urlopen(req, timeout=30) as resp:
        data = resp.read()
    if data[:4] != b"AEA1":
        raise ValueError(f"Invalid signature magic: {data[:4].hex()}")
    return data

def sign_file(input_path, output_path=None, name=None):
    """Sign a .shortcut plist file (bplist or XML)"""
    with open(input_path, "rb") as f:
        plist_data = f.read()

    if plist_data[:6] == b"bplist":
        sc = plistlib.loads(plist_data)
    elif plist_data[:5] == b"<?xml":
        sc = plistlib.loads(plist_data)
    else:
        raise ValueError(f"Unknown plist format: {plist_data[:10]}")

    shortcut_name = name or os.path.splitext(os.path.basename(input_path))[0]
    signed = sign(sc, shortcut_name)

    out = output_path or input_path.replace(".shortcut", ".signed.shortcut")
    with open(out, "wb") as f:
        f.write(signed)
    return out, len(signed)

# --- Pre-built action templates ---
ACTIONS = {
    "open_url": lambda url: {
        "WFWorkflowActionIdentifier": "is.workflow.actions.openurl",
        "WFWorkflowActionParameters": {"WFInput": url, "Show-WFInput": True},
    },
    "clipboard_set": lambda text: {
        "WFWorkflowActionIdentifier": "is.workflow.actions.setclipboard",
        "WFWorkflowActionParameters": {"WFText": text},
    },
    "clipboard_get": {
        "WFWorkflowActionIdentifier": "is.workflow.actions.getclipboard",
        "WFWorkflowActionParameters": {},
    },
    "notification": lambda title, body: {
        "WFWorkflowActionIdentifier": "is.workflow.actions.notification",
        "WFWorkflowActionParameters": {
            "WFNotificationActionTitle": title,
            "WFNotificationActionBody": body,
        },
    },
    "get_text": lambda text: {
        "WFWorkflowActionIdentifier": "is.workflow.actions.gettext",
        "WFWorkflowActionParameters": {"WFTextActionText": text},
    },
    "comment": lambda text: {
        "WFWorkflowActionIdentifier": "is.workflow.actions.comment",
        "WFWorkflowActionParameters": {"WFCommentActionText": text},
    },
}

# --- One-command builders ---
def make_dispatcher_shortcut(dispatcher_url):
    """Build the universal dispatcher shortcut"""
    actions = [
        ACTIONS["comment"](u"Minis 万能触发 - 复制文字后运行"),
        ACTIONS["clipboard_get"],
        ACTIONS["notification"](u"Minis 智能处理", u"正在分析剪贴板内容..."),
        ACTIONS["open_url"](dispatcher_url),
    ]
    return build_shortcut(u"万能触发", actions)

def make_wechat_test():
    """Build the WeChat test shortcut"""
    actions = [
        ACTIONS["clipboard_set"](u"你好\n\n打开微信后粘贴发送"),
        ACTIONS["notification"](u"消息已准备", u"打开微信→文件传输助手→粘贴发送"),
        ACTIONS["open_url"]("weixin://"),
    ]
    return build_shortcut(u"微信测试", actions)

if __name__ == "__main__":
    import argparse
    ap = argparse.ArgumentParser(description="iOS Shortcut Signer")
    ap.add_argument("input", nargs="?", help="Input .shortcut file (bplist)")
    ap.add_argument("-o", "--output", help="Output file")
    ap.add_argument("-n", "--name", help="Shortcut name")
    ap.add_argument("--wechat-test", action="store_true", help="Generate WeChat test shortcut")
    ap.add_argument("--dispatcher", help="Generate dispatcher shortcut with given URL")
    args = ap.parse_args()

    if args.wechat_test:
        sc = make_wechat_test()

        out_path = args.output or "微信测试.signed.shortcut"
        with open(out_path, "wb") as f:
            f.write(sign(sc, "微信测试"))
        print(f"OK: {out_path} ({os.path.getsize(out_path)}B)")

    elif args.dispatcher:
        sc = make_dispatcher_shortcut(args.dispatcher)
        out_path = args.output or "万能触发.signed.shortcut"
        with open(out_path, "wb") as f:
            f.write(sign(sc, "万能触发"))
        print(f"OK: {out_path} ({os.path.getsize(out_path)}B)")

    elif args.input:
        out, size = sign_file(args.input, args.output, args.name)
        print(f"OK: {out} ({size}B)")

    else:
        print("Usage: sign.py <input.shortcut> [-o output] [-n name]")
        print("       sign.py --wechat-test [-o output]")
        print("       sign.py --dispatcher URL [-o output]")

# Alias for cleaner import: sign.sign_shortcut()
sign_shortcut = sign
```
快捷指令APP只能安装经过签名的指令文件，上面代码本质是使用hubsign提供的服务对快捷指令文件进行签名。hubsign服务需通过代理请求。

告诉大模型使用参考代码对第二步生成的文件进行签名
### 第四步：安装和配置

签名后的文件用微信发给文件传输助手，点击后再点击用其他应用打开，选择快捷指令APP即可安装，这一步只是安装了快捷指令。

在自动化中创建自动化任务，监控短信信息，收到特定短信时就可以自动触发提取流程

1. 打开快捷指令 → 自动化 → 新建 →「信息」→「信息包含」填「驿站」→ 选「立即运行」→ 下一步。
2. 选「新建空白自动化」，添加「运行快捷指令」动作，选「取件码提取」。
3. 点这个动作里的「输入」，选「输入快捷指令的信息」。点「输入快捷指令的信息」，在弹出的属性里选「内容」。
4. 「快递」等其他关键词，用同样方法各建一条自动化。

如果系统版本比较旧需要进入系统“设置” > “快捷指令”，按需开启允许共享或“允许不受信任的快捷指令”。

安装好后，进行测试，如果指令不正常，就把短信信息和快捷指令提示一起告诉大模型进行修复，重复修复安装测试流程直到功能正常。

如果调试过程中遇到问题，可以把安装的指令截图，直接把图片发给大模型进行分析。