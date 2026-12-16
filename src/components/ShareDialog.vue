<template>
  <Teleport to="body">
    <div class="modal-overlay" @click.self="emit('close')">
      <div
        ref="panel"
        class="modal-panel"
        role="dialog"
        aria-modal="true"
        aria-labelledby="share-dialog-title"
      >
        <h2 id="share-dialog-title" class="modal-title">
          {{ $gettext('Share "%{name}"', { name: calendar.displayName }) }}
        </h2>

        <ul v-if="shares.length" class="list">
          <li v-for="share in shares" :key="share.PathOrToken" class="row">
            <span class="name">{{ names[share.User] || share.User.slice(0, 8) }}</span>
            <span class="hint">
              {{ share.Permissions.includes('w') ? $gettext('Can edit') : $gettext('Can view') }}
              <template v-if="!isAccepted(share)">· {{ $gettext('Not accepted yet') }}</template>
            </span>
            <oc-button appearance="raw" size="small" :disabled="busy" @click="remove(share)">
              {{ $gettext('Stop sharing') }}
            </oc-button>
          </li>
        </ul>

        <label class="field">
          <span class="hint">{{ $gettext('Add a person (type at least 3 letters)') }}</span>
          <input v-model="term" type="search" class="input" @input="search" />
        </label>
        <label class="check">
          <input v-model="canEdit" type="checkbox" />
          <span>{{ $gettext('Can edit') }}</span>
        </label>
        <ul class="list">
          <li v-for="person in candidates" :key="person.id" class="row">
            <span class="name">{{ person.displayName }}</span>
            <oc-button appearance="outline" size="small" :disabled="busy" @click="add(person)">
              {{ $gettext('Share') }}
            </oc-button>
          </li>
        </ul>

        <div class="actions">
          <oc-button appearance="outline" @click="emit('close')">{{ $gettext('Close') }}</oc-button>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { useGettext } from 'vue3-gettext'
import { useMessages, useUserStore } from '@opencloud-eu/web-pkg'
import {
  createShare,
  isAccepted,
  personName,
  removeShare,
  searchPeople,
  type Person,
  type Share,
  type SharingContext
} from '../composables/sharing'
import { useModalA11y } from '../composables/useModalA11y'

defineOptions({ name: 'ShareDialog' })

const props = defineProps<{
  context: SharingContext
  calendar: { url: string; displayName: string }
  /** Existing shares of this calendar. */
  shares: Share[]
}>()
const emit = defineEmits<{ close: []; changed: [] }>()

const { $gettext } = useGettext()
const { showErrorMessage } = useMessages()
const userStore = useUserStore()

const panel = ref<HTMLElement | null>(null)
const term = ref('')
const canEdit = ref(true)
const busy = ref(false)
const found = ref<Person[]>([])
const names = ref<Record<string, string>>({})

// The helper reacts to changes, so open it after mounting.
const open = ref(false)
useModalA11y(panel, open, { onClose: () => emit('close') })
onMounted(() => (open.value = true))

watch(
  () => props.shares,
  async (shares) => {
    for (const { User } of shares) {
      if (!names.value[User]) names.value[User] = await personName(User)
    }
  },
  { immediate: true }
)

const candidates = computed(() =>
  found.value.filter((p) => p.id !== props.context.me && !props.shares.some((s) => s.User === p.id))
)

async function search() {
  const query = term.value.trim()
  if (query.length < 3) {
    found.value = []
    return
  }
  try {
    const people = await searchPeople(query)
    // A slower, older answer must not replace a newer one.
    if (query === term.value.trim()) found.value = people
  } catch (err) {
    console.warn('[planner] user search failed:', err)
    showErrorMessage({ title: $gettext('Could not search for people') })
  }
}

async function run(action: () => Promise<void>, failure: string) {
  busy.value = true
  try {
    await action()
    emit('changed')
  } catch (err) {
    console.warn('[planner] sharing failed:', err)
    showErrorMessage({ title: failure })
  } finally {
    busy.value = false
  }
}

function add(person: Person) {
  names.value[person.id] = person.displayName
  return run(
    () =>
      createShare(
        props.context,
        props.calendar,
        person.id,
        canEdit.value,
        userStore.user?.displayName ?? ''
      ),
    $gettext('Could not share calendar')
  )
}

function remove(share: Share) {
  return run(() => removeShare(props.context, share), $gettext('Could not stop sharing'))
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.4);
}
.modal-panel {
  background: var(--oc-role-surface-container-lowest, #ffffff);
  color: var(--oc-role-on-surface, #191c1d);
  border-radius: 16px;
  padding: 16px 24px;
  width: 460px;
  max-width: 90vw;
  max-height: 85vh;
  overflow-y: auto;
}
.modal-title {
  font-size: 1.125rem;
  font-weight: 600;
  margin-bottom: 14px;
}
.list {
  list-style: none;
  margin: 0 0 12px;
  padding: 0;
}
.row {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 0;
}
.name {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}
.hint {
  font-size: 0.8125rem;
  color: var(--oc-role-on-surface-variant, #40484c);
}
.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.input {
  border: 1px solid var(--oc-role-outline-variant, #bfc8cc);
  border-radius: 4px;
  padding: 8px 12px;
  background: var(--oc-role-surface, #fbfcfe);
  color: inherit;
}
.check {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 8px 0;
}
.actions {
  display: flex;
  justify-content: flex-end;
}
</style>
