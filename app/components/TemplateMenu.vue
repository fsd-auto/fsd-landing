<script setup lang="ts">
import type { DropdownMenuItem } from '@nuxt/ui'

const _items: DropdownMenuItem[] = [{
  label: 'Starter',
  to: 'https://starter-template.nuxt.dev/'
}, {
  label: 'Landing',
  to: 'https://landing-template.nuxt.dev/',
  color: 'primary',
  checked: true,
  type: 'checkbox'
}, {
  label: 'Docs',
  to: 'https://docs-template.nuxt.dev/'
}, {
  label: 'SaaS',
  to: 'https://saas-template.nuxt.dev/'
}, {
  label: 'Dashboard',
  to: 'https://dashboard-template.nuxt.dev/'
}, {
  label: 'Chat',
  to: 'https://chat-template.nuxt.dev/'
}, {
  label: 'Portfolio',
  to: 'https://portfolio-template.nuxt.dev/'
}, {
  label: 'Changelog',
  to: 'https://changelog-template.nuxt.dev/'
}, {
  label: 'Editor',
  to: 'https://editor-template.nuxt.dev/'
}, {
  label: 'Calendar',
  to: 'https://calendar-template.nuxt.dev/'
}]
</script>
