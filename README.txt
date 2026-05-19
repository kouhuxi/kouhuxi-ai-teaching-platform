一呼一吸 AI 教学训练平台 - 本地离线交付版

一、如何本地打开

1. 保持本文件夹结构完整，不要只移动 index.html。
2. 双击 index.html 即可打开首页。
3. 首页可进入两个模块：
   - AI 标准化问诊训练
   - 口呼吸致病机制排序
4. 如果浏览器安全策略导致本地文件无法正常运行，可在本文件夹中启动一个本地静态服务器后访问：
   python -m http.server 4173
   然后打开：
   http://127.0.0.1:4173/

二、必须一起保存的文件和文件夹

请完整保存以下内容：

index.html
xiaofu-avatar.png
assets/
assets/mechanism/
js/
js/vendor/
README.txt

其中 js/vendor/ 内保存 React、ReactDOM、Babel、Tailwind 和 Lucide，本项目离线运行需要这些本地依赖。

三、机制配图位置

5 张机制排序图片位于：

assets/mechanism/airway-obstruction.png
assets/mechanism/mouth-breathing.png
assets/mechanism/tongue-lowering.png
assets/mechanism/muscle-imbalance.png
assets/mechanism/jaw-development.png

对应关系：

上气道阻塞：airway-obstruction.png
口呼吸形成：mouth-breathing.png
舌位下降：tongue-lowering.png
肌功能失衡：muscle-imbalance.png
颌骨发育异常：jaw-development.png

四、如何替换图片

1. 准备同名图片文件。
2. 替换 assets/mechanism/ 中对应图片。
3. 保持文件名不变，即可无需修改代码。
4. 如果文件名发生变化，请在 index.html 中搜索 mechanismCards，并修改对应 image 路径。

小夫头像位于：

xiaofu-avatar.png

替换头像时，建议保持文件名 xiaofu-avatar.png 不变。

五、如何修改文字

1. 用文本编辑器打开 index.html。
2. 修改页面标题、模块说明、AI 家长回答、评分提示等文字。
3. 常用搜索关键词：
   - caseProfile：病例信息
   - parentReplyRules：部分预设问答
   - evaluateQuestion：问诊关键词识别和回答逻辑
   - mechanismCards：机制排序卡片文字和图片路径
   - standardPath：标准问诊示范路径

六、如何备份项目

1. 备份整个 yihuyixi_ai_teaching_platform_final 文件夹。
2. 不要只备份 index.html，因为图片和本地 JS 依赖在子文件夹中。
3. 建议每次修改前复制一份文件夹，例如：
   yihuyixi_ai_teaching_platform_final_backup_日期
4. 也可以直接备份 zip 文件：
   yihuyixi_ai_teaching_platform_final.zip

七、离线说明

本交付版已将外部依赖改为本地相对路径。正常情况下，不需要联网即可打开和演示。
