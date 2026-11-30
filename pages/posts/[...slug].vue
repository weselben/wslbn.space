<script setup lang="ts">
const route = useRoute()

// Hosts redirect direct visits to a trailing-slash URL (CF `auto-trailing-slash`,
// Caddy `try_files`), while stored post paths and in-app links are slash-free.
// Querying the raw route path makes the client-side re-query miss, hydrate to
// null, and blank out the prerendered page.
const path = route.path.replace(/\/+$/, '') || '/'

const { data: post } = await useAsyncData(`post-${path}`, () =>
  queryCollection('posts').path(path).first(),
)

if (!post.value) {
  throw createError({ statusCode: 404, statusMessage: 'Post not found' })
}

useSeoMeta({
  title: `${post.value.title} — wslbn.space`,
  description: post.value.description,
  ogTitle: post.value.title,
  ogDescription: post.value.description,
  ogType: 'article',
  ogUrl: `https://wslbn.space${post.value.path}`,
  articlePublishedTime: post.value.date,
  articleTag: post.value.tags,
})
</script>

<template>
  <article v-if="post">
    <header class="mb-8">
      <h1 class="text-3xl font-bold tracking-tight">{{ post.title }}</h1>
      <div class="mt-2 flex flex-wrap items-center gap-x-3 gap-y-2 text-sm text-neutral-500 dark:text-stone-400">
        <time :datetime="post.date" class="whitespace-nowrap">
          {{ new Date(post.date).toLocaleDateString('en-GB', { year: 'numeric', month: 'long', day: 'numeric' }) }}
        </time>
        <span v-for="tag in post.tags" :key="tag" class="whitespace-nowrap px-2 py-0.5 rounded-full bg-neutral-100 text-neutral-600 text-xs dark:bg-stone-800/70 dark:text-stone-300">
          {{ tag }}
        </span>
      </div>
    </header>

    <ContentRenderer
      :value="post"
      class="prose prose-neutral dark:prose-invert max-w-none"
    />
  </article>
</template>
