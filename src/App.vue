<script setup lang="ts">
import { ref } from "vue";

const data = ref<string>("");
const dep = ref<string>("");
const devDep = ref<string>("");
const packageManager = ref<"npm" | "yarn" | "pnpm">("pnpm");

interface PackageJson {
  dependencies?: Record<string, string>;
  devDependencies?: Record<string, string>;
}

const generatePkgList = (deps: Record<string, string>) => {
  return Object.entries(deps)
    .map(([pkgName]) => pkgName + "@latest")
    .sort();
};

const calculate = () => {
  dep.value = "";
  devDep.value = "";
  try {
    const json: PackageJson = JSON.parse(data.value);
    if (json.dependencies) {
      dep.value = `${packageManager.value} add ${generatePkgList(json.dependencies).join(" ")}`;
    }
    if (json.devDependencies) {
      devDep.value = `${packageManager.value} add -D ${generatePkgList(json.devDependencies).join(" ")}`;
    }
  } catch (error) {
    console.error(error);
  }
};
</script>

<template>
  <div>
    <label for="data-array">
      package.json
      <textarea id="data-array" type="text" v-model="data"></textarea>
    </label>
    <label for="package-manager">
      包管理器
      <select id="package-manager" v-model="packageManager">
        <option value="npm">npm</option>
        <option value="yarn">yarn</option>
        <option value="pnpm" selected>pnpm</option>
      </select>
    </label>
    <button @click="calculate()">计算</button>
  </div>
  <div>
    依赖:
    <pre>{{ dep }}</pre>
    开发依赖:
    <pre>{{ devDep }}</pre>
  </div>
</template>
