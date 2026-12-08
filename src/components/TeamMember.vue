<script setup>
// `decorative`: the name is right below the avatar. A missing photo falls back
// to initials. With a `linkedin` URL the whole card links to that profile.
defineProps({ member: { type: Object, required: true } });
</script>

<template>
  <nldd-card
    :href="member.linkedin || null"
    :target="member.linkedin ? '_blank' : null"
    :rel="member.linkedin ? 'noopener noreferrer' : null"
    :accessible-label="member.linkedin ? `LinkedIn-profiel van ${member.name} (opent in nieuw tabblad)` : null"
  >
    <nldd-container padding="16" gap="8" horizontal-alignment="center">
      <nldd-avatar
        size="96"
        :src="member.photo"
        :name="member.name"
        decorative
      ></nldd-avatar>
      <nldd-title size="4" heading-level="3" :text="member.name"></nldd-title>
      <nldd-text size="sm" color="secondary" horizontal-alignment="center">
        {{ member.role }}
      </nldd-text>
    </nldd-container>
  </nldd-card>
</template>
