# 雪道分区造雪的供水承诺与成雪交付

## 现场口径

gun 中 spray、prime 表示设备的正常喷射和水路试机，旧型 total 仅在 boot 内。feed 为物理接管，reserve 为已发允许用水，return 才说明这部分未用额度真的归还。survey 表示实际雪面验收。wet 的 covers 为有代表性的区域，区间左闭右开。

使用配额在实际时段的累计上界计算，不同支路确认不重复。zoneJobs 的 signed 为班组实际接区。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 交班资料

handover-scenario.json 单独提供一次合成办理。先按数组顺序接收 before，之后每次只回放 branches 的一组现场来件。转接一次须在设备实际归还后连续占用所给时窗。验收签接按实际覆盖段；同一次未做的另一段必须留在待办。收到新签收不改变原合同接受范围。
