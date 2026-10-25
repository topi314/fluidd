<template>
  <v-tooltip
    right
    :disabled="isMobileViewport"
  >
    <template #activator="{ attrs, on }">
      <v-list-item
        v-bind="itemBindings(attrs)"
        link
        color="secondary"
        v-on="on"
      >
        <v-list-item-icon>
          <v-icon>{{ icon }}</v-icon>
        </v-list-item-icon>

        <v-list-item-content>
          <v-list-item-title><slot /></v-list-item-title>
        </v-list-item-content>
      </v-list-item>
    </template>
    <span>
      <slot />
      <kbd
        v-if="accelerator && enableKeyboardShortcuts"
        class="ml-2"
        >{{ accelerator }}</kbd
      >
    </span>
  </v-tooltip>
</template>

<script lang="ts">
import { Component, Mixins, Prop } from 'vue-property-decorator'
import type { RawLocation } from 'vue-router'

import { Globals } from '@/globals'
import BrowserMixin from '@/mixins/browser'
import StateMixin from '@/mixins/state'
import { eventTargetIsContentEditable, keyboardEventToKeyboardShortcut } from '@/util/event-helpers'
import isKeyOf from '@/util/is-key-of'

@Component({})
export default class AppNavItem extends Mixins(StateMixin, BrowserMixin) {
  @Prop({ type: String })
  readonly title!: string

  @Prop({ type: [String, Object] })
  readonly to?: RawLocation

  @Prop({ type: String })
  readonly href?: string

  @Prop({ type: Boolean })
  readonly exact?: boolean

  @Prop({ type: String })
  readonly icon?: string

  itemBindings(attrs: Record<string, unknown>) {
    const link = this.href
      ? {
          href: this.href,
          target: '_blank',
          rel: 'noopener noreferrer'
        }
      : {
          to: typeof this.to === 'string' ? { name: this.to } : this.to,
          exact: this.exact
        }

    return {
      ...attrs,
      ...link
    }
  }

  get routeName(): string | undefined {
    return typeof this.to === 'string' ? this.to : undefined
  }

  get accelerator(): string | undefined {
    return this.routeName && isKeyOf(this.routeName, Globals.KEYBOARD_SHORTCUTS)
      ? Globals.KEYBOARD_SHORTCUTS[this.routeName]
      : undefined
  }

  get enableKeyboardShortcuts(): boolean {
    return this.$typedState.config.uiSettings.general.enableKeyboardShortcuts
  }

  handleKeyDown(event: KeyboardEvent) {
    if (!this.enableKeyboardShortcuts || !this.accelerator) {
      return
    }

    const shortcut = keyboardEventToKeyboardShortcut(event)

    if (
      shortcut === this.accelerator &&
      !eventTargetIsContentEditable(event) &&
      this.routeName != null &&
      this.$route.name !== this.routeName
    ) {
      event.preventDefault()

      this.$router.push({ name: this.routeName })
    }
  }

  mounted() {
    window.addEventListener('keydown', this.handleKeyDown, false)
  }

  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeyDown)
  }
}
</script>
