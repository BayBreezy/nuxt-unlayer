<template>
  <EmailEditorDemo :initial-design="sample" />
  <UiSonner />
</template>

<script setup lang="ts">
  import sampleJson from "@@/sample.json";

  import type { JSONTemplate } from "#unlayer/props";

  // JSON imports widen string literals (e.g. `type: "text"` becomes `string`), so content
  // items can't match JSONTemplate's union keyed on `type`, and TS won't allow a direct cast.
  // The file is a design exported from Unlayer, so going through `unknown` is safe.
  const sample = sampleJson as unknown as JSONTemplate;

  definePageMeta({ layout: "default" });

  useSeoMeta({
    title: "Nuxt Unlayer — Live Demo",
    description: "Drag-and-drop email builder for Nuxt, powered by Unlayer.",
    ogTitle: "Nuxt Unlayer",
    ogDescription: "Drag-and-drop email builder for Nuxt, powered by Unlayer.",
    ogImage: "/image.jpg",
    twitterCard: "summary_large_image",
  });
</script>
