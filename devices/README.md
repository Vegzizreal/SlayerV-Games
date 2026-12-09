# Device pages

Every installer page carries two things, in this order:

1. The install button:

```html
<script type="module" src="esp-web-tools/install-button.js"></script>
<esp-web-install-button manifest="manifest.json"></esp-web-install-button>
```

2. The Logs row below it. The serial log console lives inside the
install dialog (its "Logs & console" entry, same connection as the
install — the port has exactly one reader). The row opens that
dialog; it never opens the port itself:

```html
<div id="ewt-logs" style="display:flex;align-items:center;gap:16px;background:#1e2129;border-radius:12px;padding:16px 20px;margin:12px auto 0;max-width:560px;box-sizing:border-box;font-family:system-ui,sans-serif">
  <span style="font-size:17px;font-weight:600;color:#e8eaf0;flex:1">Logs &amp; console</span>
  <button type="button" id="ewt-logs-btn" style="background:#2e3543;color:#e8eaf0;border:0;padding:10px 18px;border-radius:8px;font-size:15px;cursor:pointer">Open</button>
</div>
<script>
(function(){var b=document.getElementById("ewt-logs-btn");if(!b)return;b.addEventListener("click",function(){var ib=document.querySelector("esp-web-install-button");if(!ib||!ib.shadowRoot)return;var inner=ib.shadowRoot.querySelector("button");if(inner){inner.click();return;}var slot=ib.shadowRoot.querySelector("slot");if(slot)slot.dispatchEvent(new MouseEvent("click",{bubbles:true}));});})();
</script>
```

New device page: name + one row per build + the Logs row. Nothing else.
