[package.json](https://github.com/user-attachments/files/35600488/package.json)
{
  "name": "report-qr-netlify",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "dependencies": {
    "@netlify/blobs": "^8.1.0"
  }
}
[README-部署说明.txt](https://github.com/user-attachments/files/35600502/README-.txt)
# 报告二维码查询系统（Netlify 版）

## 功能
- 管理页面填写报告编号、估价委托人、项目名称、出具日期。
- 保存后由 Netlify Function 写入 Netlify Blobs。
- 每条报告记录分配唯一短 ID；二维码只编码 `https://你的域名/?id=短ID`。
- 微信扫码访问同一个 HTTPS 站点，网页通过 ID 从后台读取报告。
- 修改已有记录时，填写原报告 ID 并保存；原二维码继续指向同一 ID，因此展示更新后的内容。
- 二维码使用深蓝色纯方块点阵、直角定位框、白色背景，不使用圆角、渐变或 Logo。

## 部署步骤
1. 将本项目文件夹内容上传到 GitHub 仓库。
2. 在 Netlify 选择 **Add new site → Import an existing project**，连接该仓库。
3. Build settings：
   - Build command：留空
   - Publish directory：`.`
4. 在 Netlify 站点 **Project configuration → Environment variables** 添加：
   - Key：`REPORT_ADMIN_TOKEN`
   - Value：自行设置一段足够长、不可猜测的管理密钥
5. 触发一次重新部署。Netlify Functions 会自动部署；首次启用 Blobs 时由 Netlify 托管存储。
6. 打开站点根网址进入管理页，输入管理密钥，填写报告信息并点「保存报告并生成二维码」。
7. 下载二维码。用中国微信扫一扫测试公网网址是否可访问。

## 重要说明
- 不要把管理密钥写进 HTML、GitHub 仓库或公开分享给扫码访客。
- 报告数据存储在 Netlify Blobs；不要把此站点的管理密钥交给不可信人员。
- 本项目提供信息展示和数据读取，不会自动证明报告真实、备案或具有法律效力。若要作为正式真伪核验，需要由报告出具机构提供可信的报告数据来源、权限管理及审计机制。
- 微信能否打开还取决于域名在中国大陆网络环境中的可访问性及微信平台规则；上线后必须用实际微信客户端测试。
[index.html](https://github.com/user-attachments/files/35600508/index.html)
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>报告信息查询</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f5f5f5;color:#333;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
.header{background:#087cf0;color:#fff;padding:24px 20px 27px}
.header h2{font-size:22px;line-height:1.45;margin:0 0 10px}
.header p{font-size:15px;line-height:1.6;margin:0}
.notice{max-width:760px;margin:12px auto 0;padding:10px 14px;background:#fff8e8;border:1px solid #e6b85c;color:#805b12;font-size:13px;line-height:1.6}
.card,.admin{max-width:760px;margin:15px auto;background:#fff;padding:34px 22px;box-shadow:0 2px 8px #0000000d}
.card h1{text-align:center;color:#2c9b57;font-size:25px;line-height:1.5;margin:8px 0 10px}
.card .sub{text-align:center;color:#777;font-size:16px;margin:0 0 38px}
table{width:100%;border-collapse:collapse;table-layout:fixed;text-align:left}
td{padding:17px 10px;border-bottom:1px solid #e9e9e9;font-size:17px;line-height:1.5;overflow-wrap:anywhere}
td:first-child{width:36%;color:#777;white-space:nowrap}
.admin h3{font-size:18px;margin:0 0 16px}
.field{margin:0 0 13px}
label{display:block;font-size:14px;color:#555;margin:0 0 6px}
input{width:100%;padding:11px 12px;border:1px solid #d5dbe3;border-radius:0;font-size:15px}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
button{border:0;border-radius:0;padding:12px 17px;font-size:14px;cursor:pointer}
.primary{background:#087cf0;color:white}
.secondary{background:#edf2f7;color:#234}
#qrArea{display:none;text-align:center;margin-top:20px;padding-top:18px;border-top:1px solid #eee}
#qrcode{display:flex;justify-content:center;align-items:center;min-height:270px;background:#fff}
#qrcode canvas,#qrcode img{display:block;max-width:100%;height:auto!important}
.small{font-size:13px;line-height:1.6;color:#777;overflow-wrap:anywhere}
.status{font-size:13px;line-height:1.6;margin-top:12px;color:#9a5b00;overflow-wrap:anywhere}
.footer{text-align:center;color:#aaa;padding:22px 15px 36px;font-size:14px}
.admin-only{display:block}
body.public-view .admin-only,body.public-view .notice{display:none}
body.public-view .card{margin-top:15px;padding:42px 22px 30px}
@media(max-width:800px){.notice,.card,.admin{margin-left:15px;margin-right:15px}}
</style>
</head>
<body>
<header class="header">
  <h2>陕西德勤房地产资产评估有限公司</h2>
  <p>报告信息查询（请确认以下信息与您收到的报告一致）</p>
</header>
<div class="notice"><b>演示 / 测试页面：</b>本页面用于报告信息展示。页面展示不等同于真实备案或报告真伪核验，请以机构正式核验系统为准。</div>

<main>
<section class="card" id="reportCard">
  <h1 id="resultTitle">报告信息查询</h1>
  <p class="sub" id="resultSub">请核对以下信息</p>
  <table>
    <tr><td>报告编号</td><td id="vNo">—</td></tr>
    <tr><td>估价委托人</td><td id="vClient">—</td></tr>
    <tr><td>项目名称</td><td id="vProject">—</td></tr>
    <tr><td>估价师</td><td id="vAppraisers">田大伟、郭艳云</td></tr>
    <tr><td>出具日期</td><td id="vDate">—</td></tr>
  </table>
</section>

<section class="admin admin-only" id="adminPanel">
  <h3>报告信息管理</h3>
  <div class="field"><label for="token">管理密钥（由 Netlify 环境变量 REPORT_ADMIN_TOKEN 设置）</label><input id="token" type="password" autocomplete="off" placeholder="输入管理密钥"></div>
  <div class="field"><label for="reportId">报告 ID（更新已有报告时填写；新报告留空）</label><input id="reportId" type="text" placeholder="新建时自动生成"></div>
  <div class="field"><label for="editNo">报告编号</label><input id="editNo" maxlength="120" placeholder="例如：陕德勤房估字（2026）第 137 号"></div>
  <div class="field"><label for="editClient">估价委托人</label><input id="editClient" maxlength="180" placeholder="填写估价委托人"></div>
  <div class="field"><label for="editProject">项目名称</label><input id="editProject" maxlength="220" placeholder="填写项目名称"></div>
  <div class="field"><label for="editDate">出具日期</label><input id="editDate" type="date"></div>
  <div class="actions">
    <button class="primary" id="saveBtn">保存报告并生成二维码</button>
    <button class="secondary" id="loadBtn">按 ID 读取报告</button>
  </div>
  <div id="qrArea">
    <h3>本报告专属二维码</h3>
    <div id="qrcode"></div>
    <p class="small" id="qrLink"></p>
    <div class="actions" style="justify-content:center">
      <button class="secondary" id="downloadBtn">下载二维码 PNG</button>
      <button class="secondary" id="copyBtn">复制查询链接</button>
    </div>
  </div>
  <div class="status" id="status" role="status"></div>
</section>
</main>
<footer class="footer">本页面为信息展示模拟页</footer>

<script src="https://cdn.jsdelivr.net/npm/qr-code-styling@1.9.2/lib/qr-code-styling.js"></script>
<script>
(() => {
 const $ = id => document.getElementById(id);
 const api = '/.netlify/functions/reports';
 let currentQr = null;
 let currentUrl = '';
 const params = new URLSearchParams(location.search);
 const requestedId = params.get('id');

 function setStatus(message, good=false) {
   $('status').textContent = message;
   $('status').style.color = good ? '#16803c' : '#9a5b00';
 }
 function showReport(r) {
   $('vNo').textContent = r.reportNo || '—';
   $('vClient').textContent = r.client || '—';
   $('vProject').textContent = r.project || '—';
   $('vDate').textContent = r.date || '—';
   $('resultTitle').textContent = '您查询的报告信息如下';
   $('resultSub').textContent = '请核对以下信息';
 }
 function fillForm(r) {
   $('reportId').value = r.id || '';
   $('editNo').value = r.reportNo || '';
   $('editClient').value = r.client || '';
   $('editProject').value = r.project || '';
   $('editDate').value = r.date || '';
 }
 function shortUrl(id) {
   const u = new URL(location.href);
   u.search = '';
   u.hash = '';
   u.searchParams.set('id', id);
   return u.toString();
 }
 function renderQr(url) {
   if (typeof QRCodeStyling === 'undefined') {
     setStatus('二维码组件未能加载。请检查网络连接后刷新页面。');
     return;
   }
   $('qrcode').innerHTML = '';
   // 简洁方块矩阵：纯色方块、直角定位框、无渐变、无圆角、无 logo。
   currentQr = new QRCodeStyling({
     width: 260, height: 260, type: 'canvas', data: url,
     margin: 4, qrOptions: { errorCorrectionLevel: 'L' },
     dotsOptions: { color: '#21166f', type: 'square' },
     cornersSquareOptions: { color: '#21166f', type: 'square' },
     cornersDotOptions: { color: '#21166f', type: 'square' },
     backgroundOptions: { color: '#ffffff' }
   });
   currentQr.append($('qrcode'));
   currentUrl = url;
   $('qrLink').textContent = '查询链接：' + url;
   $('qrArea').style.display = 'block';
 }
 async function loadReport(id, publicMode=false) {
   const response = await fetch(api + '?id=' + encodeURIComponent(id));
   const payload = await response.json();
   if (!response.ok) throw new Error(payload.error || '读取报告失败');
   showReport(payload.report);
   if (!publicMode) fillForm(payload.report);
 }
 async function saveReport() {
   const token = $('token').value.trim();
   const report = {
     id: $('reportId').value.trim(),
     reportNo: $('editNo').value.trim(),
     client: $('editClient').value.trim(),
     project: $('editProject').value.trim(),
     date: $('editDate').value
   };
   if (!token) return setStatus('请先输入管理密钥。');
   if (!report.reportNo || !report.client || !report.project || !report.date) return setStatus('请完整填写报告编号、估价委托人、项目名称和出具日期。');
   try {
     $('saveBtn').disabled = true;
     setStatus('正在保存报告信息…');
     const response = await fetch(api, {
       method: 'POST',
       headers: {'Content-Type':'application/json','Authorization':'Bearer '+token},
       body: JSON.stringify(report)
     });
     const payload = await response.json();
     if (!response.ok) throw new Error(payload.error || '保存失败');
     fillForm(payload.report);
     showReport(payload.report);
     const url = shortUrl(payload.report.id);
     renderQr(url);
     setStatus('报告已保存，专属二维码已生成。请下载二维码并用微信实际测试。', true);
   } catch (error) {
     setStatus(error.message || '保存失败，请检查网络和管理密钥。');
   } finally {
     $('saveBtn').disabled = false;
   }
 }
 $('saveBtn').addEventListener('click', saveReport);
 $('loadBtn').addEventListener('click', async () => {
   const id = $('reportId').value.trim();
   if (!id) return setStatus('请先填写报告 ID。');
   try { await loadReport(id); setStatus('已读取报告，可修改后重新保存。', true); }
   catch(e) { setStatus(e.message); }
 });
 $('copyBtn').addEventListener('click', async () => {
   if (!currentUrl) return;
   try { await navigator.clipboard.writeText(currentUrl); setStatus('查询链接已复制。', true); }
   catch(e) { setStatus('复制失败，请手动复制上方链接。'); }
 });
 $('downloadBtn').addEventListener('click', () => {
   if (currentQr) currentQr.download({name:'报告专属二维码', extension:'png'});
 });

 if (requestedId) {
   document.body.classList.add('public-view');
   $('adminPanel').style.display = 'none';
   loadReport(requestedId, true).catch(err => {
     $('resultTitle').textContent = '暂未找到该报告';
     $('resultSub').textContent = err.message || '请核对二维码或联系报告出具机构';
   });
 } else {
   // 管理页面初始空白，避免误把演示默认数据当作正式记录。
   $('editDate').value = new Date().toISOString().slice(0,10);
 }
})();
</script>
</body>
</html>
