<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Baixar app</title>
  <style>
    body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif; padding:20px; text-align:center; }
    .box { max-width:480px; margin:40px auto; }
    a.button { display:inline-block; padding:12px 18px; margin:8px 0; text-decoration:none; border-radius:8px; border:1px solid #ccc; }
    .links { margin-top:20px; }
    small { color:#666; }
  </style>
  <script>
    const ANDROID_LINK = "https://play.google.com/store/apps/details?id=igreja.digital.igrejadigitalsoftware";
    const IOS_LINK = "https://apps.apple.com/app/id1479885666";

    function isAndroid() {
      return /android/i.test(navigator.userAgent || navigator.vendor || window.opera);
    }
    function isIOS() {
      return /iPad|iPhone|iPod/.test(navigator.userAgent) && !window.MSStream;
    }

    window.addEventListener("DOMContentLoaded", function() {
      if (isAndroid()) {
        setTimeout(() => window.location.href = ANDROID_LINK, 300);
      } else if (isIOS()) {
        setTimeout(() => window.location.href = IOS_LINK, 300);
      } else {
        document.getElementById('fallback').style.display = 'block';
      }
    });
  </script>
</head>
<body>
  <div class="box">
    <h1>Baixe nosso app</h1>
    <p>Você será redirecionado automaticamente para a loja apropriada.</p>

    <div id="fallback" style="display:none;">
      <p>Se não for redirecionado, escolha sua plataforma:</p>
      <div class="links">
        <a class="button" href="https://play.google.com/store/apps/details?id=igreja.digital.igrejadigitalsoftware">Android — Google Play</a><br>
        <a class="button" href="https://apps.apple.com/app/id1479885666">iOS — App Store</a>
      </div>
      <p><small>Caso não seja redirecionado, clique no botão acima.</small></p>
    </div>

    <p style="margin-top:18px;"><small>Se estiver usando como página de portal cativo, use essa URL como redirecionamento no seu sistema.</small></p>
  </div>
</body>
</html>
