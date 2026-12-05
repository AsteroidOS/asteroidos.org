---
title: Google Pixel Watch 2
deviceNames: [ aurora ]
section: install
layout: aw-install
init_boot: true
vendor_kernel_boot: true
bare_boot_names: true
nightlyonly: true
installParts: [ install-prepare-adb, install-unlock-adb-pixel, install-full-pixel ]
---
<div class="callout callout-warning">
    <h4>Variant Warning!</h4>
    <p>Only the Google Pixel Watch 2 is supported. The first Pixel Watch and the Pixel Watch 3 are different devices and these instructions do not apply to them. See the list on the <a href="{{rel 'wiki/porting-status'}}">porting status</a> page to find out if your model is supported.</p>
</div>
<div class="callout callout-danger">
    <h4>Firmware Requirement!</h4>
    <p>This port is built against the Wear OS build <code>TWD9.240405.001</code> (April 2024), available from <a href="https://developers.google.com/android/images-watch" target="_blank" rel="noopener noreferrer">Google's factory images for Wear OS devices</a>. Flash that build first and do not let Wear OS install updates on top of it.</p>
    <p>AsteroidOS keeps using the stock vendor partition and finds it at fixed positions that the factory flash of this exact build produces. No other version has been tested.</p>
</div>
<div class="callout callout-warning">
    <h4>No temporary install</h4>
    <p>The dual-boot installation offered for other watches is not possible here. AsteroidOS replaces Wear OS, so make a <a href="https://asteroidos.org/wiki/backup/">backup</a> before you begin.</p>
</div>
<div class="callout callout-info">
    <h4>USB Info</h4>
    <p>USB support is marked "partial" because only an ADB connection is available. SSH over USB is not offered on this watch yet.</p>
</div>
<div class="callout callout-info">
    <h4>Crown</h4>
    <p>The rotating crown is not supported. The watch is operated by touch.</p>
</div>
