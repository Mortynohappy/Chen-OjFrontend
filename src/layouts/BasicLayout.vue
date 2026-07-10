<script setup lang="ts">
import GlobaHeader from "@/components/GlobaHeader.vue";
</script>
<template>
  <div id="basicLayout">
    <a-layout style="height: 400px">
      <a-layout-header class="header"
        ><GlobaHeader></GlobaHeader>
      </a-layout-header>
      <a-layout-content class="content">
        <router-view></router-view>
      </a-layout-content>
      <a-layout-footer class="footer">
        <a href="" target="_blank"> by chen </a>
      </a-layout-footer>
    </a-layout>
  </div>
</template>

<style scoped>
#basicLayout {
}

#basicLayout .header {
  box-shadow: #eee 1px 1px 5px;
}
#basicLayout .content {
  background: linear-gradient(to right, #bbb, #ffff);
  margin-bottom: 16px;
}

#basicLayout .footer {
  background: #efefef;
}
</style>
