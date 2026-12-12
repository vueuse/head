<h1 align="center">@vueuse/head (Deprecated)</h1>

> [!WARNING]
> **`@vueuse/head` is deprecated and this repository is archived.** Please migrate to [Unhead](https://unhead.unjs.io) (`@unhead/vue`). This package will no longer receive features, bug fixes, or security updates.

<p align="center">
<a href="https://www.npmjs.com/package/@vueuse/head" target="__blank"><img src="https://img.shields.io/npm/v/@vueuse/head?style=flat&colorA=002438&colorB=28CF8D" alt="NPM version"></a>
<a href="https://www.npmjs.com/package/@vueuse/head" target="__blank"><img alt="NPM Downloads" src="https://img.shields.io/npm/dm/@vueuse/head?flat&colorA=002438&colorB=28CF8D"></a>
<a href="https://github.com/vueuse/head" target="__blank"><img alt="GitHub stars" src="https://img.shields.io/github/stars/vueuse/head?flat&colorA=002438&colorB=28CF8D"></a>
</p>

<p align="center">
Document head management for Vue. Superseded by <a href="https://unhead.unjs.io/">Unhead</a>.
</p>

## Deprecated in favor of Unhead

`@vueuse/head` has been deprecated in favor of [Unhead](https://unhead.unjs.io) (`@unhead/vue`). This repository is archived and no longer maintained.

[Unhead](https://unhead.unjs.io) is a framework-agnostic document head manager with a focus on DX and performance. It powers Nuxt core and is part of the UnJS ecosystem.

- [Unhead Vue installation guide](https://unhead.unjs.io/docs/vue/head/guides/get-started/installation)
- [Migration guide](https://unhead.unjs.io/docs/vue/head/guides/get-started/migration)

## Migrating to Unhead from `@vueuse/head`

```bash
pnpm remove @vueuse/head
pnpm add @unhead/vue
```

Replace all imports of `@vueuse/head` with `@unhead/vue`.

If you're using the `<Head>` component, import it from `@unhead/vue/components`.

## Sponsors

<p align="center">
  <a href="https://raw.githubusercontent.com/harlan-zw/static/main/sponsors.svg">
    <img src='https://raw.githubusercontent.com/harlan-zw/static/main/sponsors.svg'/>
  </a>
</p>


## License

MIT &copy; [EGOIST](https://egoist.sh)
MIT License © 2022-PRESENT [Harlan Wilton](https://github.com/harlan-zw)
