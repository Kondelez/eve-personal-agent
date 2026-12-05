<script setup lang="ts">
import type { DropdownMenuItem } from "@nuxt/ui";
import type { UIMessage } from "ai";
import { authClient } from "~/lib/auth-client";
import type { AccountChat } from "#shared/types/account-chat";
import { chatMediaId } from "#shared/chat-media";
import { FILE_ACCEPT, MAX_CHAT_FILES, MAX_CHAT_FILE_BYTES, MAX_CHAT_TEXT_LENGTH, PHOTO_ACCEPT, prepareChatFile } from "~/utils/chat/attachments";
import type { ChatAttachment, ChatDraft } from "~/utils/chat/attachments";
import { useAuthorizationChallenges } from "~/composables/chat/useAuthorizationChallenges";
import { useChatSession } from "~/composables/chat/useChatSession";

const props = defineProps<{ chat: AccountChat; pendingMessage?: ChatDraft }>();
const emit = defineEmits<{ recover: [draft: ChatDraft]; sent: [] }>();
const searchOpen = defineModel<boolean>("searchOpen", { default: false });
const startOpen = defineModel<boolean>("startOpen", { default: false });

const {
  messages,
  status,
  error: chatError,
  isBusy,
  send,
  respond,
  cancel,
  retry,
  isSms,
  messageKey,
  originalPrompt,
  regenerate,
} = useChatSession(props.chat, draft => emit("recover", draft));

const { pendingChallenges, failedChallenges, tryResumeConnectedChallenges } = useAuthorizationChallenges();

const input = ref("");
const viewport = useTemplateRef("viewport");
const composer = useTemplateRef("composer");
const photosInput = useTemplateRef("photosInput");
const cameraInput = useTemplateRef("cameraInput");
const filesInput = useTemplateRef("filesInput");
const attachments = shallowRef<ChatAttachment[]>([]);
const preparingFiles = ref(false);
const submitting = ref(false);
const dictating = ref(false);
const draggingFiles = ref(false);
let dragDepth = 0;

const view = authClient.useSession();
const localHour = ref<number>();
onMounted(() => { localHour.value = new Date().getHours(); });

const greeting = computed(() => {
  const hour = localHour.value;
  if (hour === undefined) return "How can I help today?";

  const firstName = view.value?.data?.user?.name?.trim().split(/\s+/)[0];
  const time = hour < 12 ? "Good morning" : hour < 18 ? "Good afternoon" : "Good evening";
  return firstName ? `${time}, ${firstName}` : time;
});

const attachmentError = ref("");
const composerDisabled = computed(() => preparingFiles.value || submitting.value || dictating.value || !!regenerating.value);
const hasDraft = computed(() => Boolean(input.value.trim() || attachments.value.length));
const canSend = computed(() => hasDraft.value && !isBusy.value && !composerDisabled.value);

defineShortcuts({
  meta_u: {
    usingInput: true,
    handler: () => {
      if (!submitting.value && !dictating.value) filesInput.value?.click();
    },
  },
});

const attachmentOptions: DropdownMenuItem[] = [
  { label: "Photos", icon: "i-lucide-images", onSelect: () => photosInput.value?.click() },
  { label: "Take photo", icon: "i-lucide-camera", onSelect: () => cameraInput.value?.click() },
  { label: "Files", icon: "i-lucide-file-up", onSelect: () => filesInput.value?.click() },
];

async function addFiles(files: readonly File[]) {
  if (!files.length || preparingFiles.value || submitting.value || dictating.value) return;
  preparingFiles.value = true;
  attachmentError.value = "";
  try {
    for (const file of files) {
      if (attachments.value.length >= MAX_CHAT_FILES) {
        attachmentError.value = `Choose up to ${MAX_CHAT_FILES} attachments per message.`;
        break;
      }

      const remaining = MAX_CHAT_FILE_BYTES - attachments.value.reduce((total, current) => total + current.size, 0);
      try {
        const attachment = await prepareChatFile(file, remaining);
        attachments.value = [...attachments.value, attachment];
      }
      catch (error) {
        attachmentError.value = error instanceof Error ? error.message : "Could not attach this file.";
      }
    }
  }
  finally {
    preparingFiles.value = false;
  }
}

function onPick(event: Event) {
  const target = event.target as HTMLInputElement;
  const files = Array.from(target.files ?? []);
  target.value = "";
  void addFiles(files);
}

function onPaste(event: ClipboardEvent) {
  const files = Array.from(event.clipboardData?.files ?? []);
  if (!files.length) return;
  if (!event.clipboardData?.getData("text/plain")) event.preventDefault();
  void addFiles(files);
}

function onDragEnter(event: DragEvent) {
  if (!event.dataTransfer?.types.includes("Files")) return;
  draggingFiles.value = true;
  dragDepth += 1;
}

function onDragLeave() {
  dragDepth = Math.max(0, dragDepth - 1);
  if (!dragDepth) draggingFiles.value = false;
}

function onDragOver(event: DragEvent) {
  if (event.dataTransfer?.types.includes("Files")) event.preventDefault();
}

function onDrop(event: DragEvent) {
  draggingFiles.value = false;
  dragDepth = 0;
  const files = Array.from(event.dataTransfer?.files ?? []);
  if (!files.length) return;
  event.preventDefault();
  void addFiles(files);
}

function removeAttachment(id: string) {
  attachments.value = attachments.value.filter(file => file.id !== id);
  attachmentError.value = "";
}

const starters = [
  { label: "Plan my day", icon: "i-lucide-calendar-days", prompt: "Help me plan my day." },
  { label: "Draft a message", icon: "i-lucide-pen-line", prompt: "Help me draft a message." },
  { label: "What do you remember?", icon: "i-lucide-sparkles", prompt: "What do you know about me?" },
];

function insertTranscript(text: string) {
  input.value = [input.value.trimEnd(), text].filter(Boolean).join(" ").slice(0, MAX_CHAT_TEXT_LENGTH);
  focusComposer();
}

function chooseStarter(prompt: string) {
  input.value = prompt;
  focusComposer();
}

function focusComposer() {
  void nextTick(() => composer.value?.textareaRef?.focus());
}

// Replay rebuilds pending sign-ins after mount; check each as it appears, in
// case the connector was connected from Settings in the meantime.
watch(() => pendingChallenges.value.length, (count, previous) => {
  if (import.meta.client && count > (previous ?? 0)) {
    void tryResumeConnectedChallenges({ skipIfBusy: isBusy.value });
  }
});

const atLatest = ref(true);

function updateScroll() {
  const el = viewport.value;
  if (!el) return;
  atLatest.value = el.scrollHeight - el.scrollTop - el.clientHeight < 96;
}

function jumpToLatest(smooth = true) {
  const el = viewport.value;
  if (!el) return;
  atLatest.value = true;
  el.scrollTo({ top: el.scrollHeight, behavior: smooth ? "smooth" : "instant" });
}

watch(startOpen, (open) => {
  if (!open) jumpToLatest(false);
}, { flush: "post" });

onMounted(() => {
  void tryResumeConnectedChallenges({ skipIfBusy: isBusy.value });

  if (import.meta.client) {
    const onFocus = () => {
      void tryResumeConnectedChallenges({ skipIfBusy: isBusy.value });
    };
    window.addEventListener("focus", onFocus);
    onUnmounted(() => window.removeEventListener("focus", onFocus));
  }

  if (props.pendingMessage) void submitDraft(props.pendingMessage);
});

const actionError = ref<Error>();
const copied = ref("");
let copiedTimer: ReturnType<typeof setTimeout> | undefined;
const toast = useToast();

onUnmounted(() => clearTimeout(copiedTimer));

async function submitDraft(draft: ChatDraft) {
  startOpen.value = false;
  submitting.value = true;
  actionError.value = undefined;
  jumpToLatest(false);
  try {
    if (await send(draft)) emit("sent");
  }
  catch (error) {
    actionError.value = error instanceof Error ? error : new Error("Could not send your message.");
    input.value = draft.text;
    attachments.value = [...draft.attachments];
  }
  finally {
    submitting.value = false;
  }
}

function handleSubmit() {
  const text = input.value.trim().slice(0, MAX_CHAT_TEXT_LENGTH);
  if (isBusy.value || composerDisabled.value || (!text && !attachments.value.length)) return;
  const draft = { text, attachments: attachments.value };
  input.value = "";
  attachments.value = [];
  attachmentError.value = "";
  void submitDraft(draft);
}

function sendAttachmentOnly(event: KeyboardEvent) {
  if (!(event.target instanceof HTMLTextAreaElement) || event.isComposing || event.shiftKey || input.value.trim() || !attachments.value.length) return;
  event.preventDefault();
  handleSubmit();
}

async function retryLast() {
  if (submitting.value) return;
  submitting.value = true;
  actionError.value = undefined;
  try {
    await retry();
  }
  catch (error) {
    actionError.value = error instanceof Error ? error : new Error("Could not retry your message.");
  }
  finally {
    submitting.value = false;
  }
}

function textOf(message: UIMessage) {
  return message.parts.filter(part => part.type === "text").map(part => part.text).join("\n\n");
}

async function copyMessage(message: UIMessage) {
  const text = textOf(message);
  if (!text) return;
  try {
    await navigator.clipboard.writeText(text);
    copied.value = message.id;
    clearTimeout(copiedTimer);
    copiedTimer = setTimeout(() => {
      if (copied.value === message.id) copied.value = "";
    }, 1800);
  }
  catch {
    toast.add({ title: "Could not copy the message", color: "error" });
  }
}

const voteOptions = [1, -1] as const;
type ChatVote = typeof voteOptions[number];
const { data: initialVotes, error: votesError } = useFetch<{ votes: { messageId: string; vote: ChatVote }[] }>("/api/chat/votes", {
  server: false,
});
const voteChanges = shallowRef<Record<string, ChatVote | null>>({});
const votePending = shallowRef(new Set<string>());
const regenerating = ref<string>();
const votes = computed(() => ({
  ...Object.fromEntries(initialVotes.value?.votes.map(({ messageId, vote }) => [messageId, vote]) ?? []),
  ...voteChanges.value,
}));

async function voteFor(message: UIMessage, value: ChatVote) {
  const key = messageKey(message);
  if (votePending.value.has(key)) return;
  const previous = votes.value[key] ?? null;
  const vote = previous === value ? null : value;
  votePending.value = new Set([...votePending.value, key]);
  voteChanges.value = { ...voteChanges.value, [key]: vote };
  try {
    await $fetch("/api/chat/votes", { method: "PUT", body: { messageId: key, vote } });
  }
  catch {
    voteChanges.value = { ...voteChanges.value, [key]: previous };
    toast.add({ title: "Could not save feedback", color: "error" });
  }
  finally {
    votePending.value = new Set([...votePending.value].filter(pending => pending !== key));
  }
}

function canRegenerate(message: UIMessage) {
  const prompt = originalPrompt(message.id);
  return prompt?.parts.some(part => (part.type === "text" && part.text.trim()) || (part.type === "file" && chatMediaId(part.url)));
}

async function regenerateReply(message: UIMessage) {
  if (regenerating.value || submitting.value || dictating.value || isBusy.value) return;
  regenerating.value = message.id;
  jumpToLatest(false);
  try {
    await regenerate(message.id);
    jumpToLatest(false);
  }
  catch (error) {
    toast.add({
      title: "Could not regenerate reply",
      description: error instanceof Error ? error.message : undefined,
      color: "error",
    });
  }
  finally {
    regenerating.value = undefined;
  }
}

const finder = useTemplateRef("finder");
const search = ref("");
const matchIndex = ref(0);
const matches = computed(() => {
  const needle = search.value.trim().toLocaleLowerCase();
  if (!needle) return [];
  return messages.value.filter(message => message.parts.some((part) => {
    const text = part.type === "text" ? part.text : part.type === "file" ? part.filename : undefined;
    return text?.toLocaleLowerCase().includes(needle);
  })).map(message => message.id);
});
const activeMatch = computed(() => searchOpen.value ? matches.value[matchIndex.value] : undefined);

watch(search, () => { matchIndex.value = 0; });
watch(matches, (results) => {
  if (matchIndex.value >= results.length) matchIndex.value = 0;
});
watch(searchOpen, async (open) => {
  if (open) {
    startOpen.value = false;
    await nextTick();
    finder.value?.inputRef?.focus();
  }
  else {
    search.value = "";
  }
});
watch(activeMatch, (id) => {
  if (!id) return;
  atLatest.value = false;
  viewport.value?.querySelector(`[data-message-id="${CSS.escape(id)}"]`)?.scrollIntoView({ block: "center" });
}, { flush: "post" });

function stepMatch(direction: number) {
  if (!matches.value.length) return;
  matchIndex.value = (matchIndex.value + direction + matches.value.length) % matches.value.length;
}

function handleInputResponses(responses: Parameters<typeof respond>[0]) {
  void respond(responses);
}
</script>

<template>
  <div
    class="eve-chat relative flex min-h-0 min-w-0 flex-1 flex-col bg-default"
    @dragenter="onDragEnter"
    @dragleave="onDragLeave"
    @dragover="onDragOver"
    @drop="onDrop"
  >
    <div
      v-if="draggingFiles"
      class="pointer-events-none absolute inset-3 z-30 grid place-items-center rounded-2xl border-2 border-dashed border-(--eve-accent) bg-default/92 backdrop-blur-xs"
      aria-hidden="true"
    >
      <span class="flex items-center gap-2 text-sm font-medium text-highlighted">
        <UIcon name="i-lucide-upload" class="size-4 text-(--eve-accent)" />
        Drop files to attach
      </span>
    </div>

    <div v-if="searchOpen && !startOpen" class="shrink-0 border-b border-default bg-default px-3 py-2 sm:px-6">
      <form class="mx-auto flex w-full max-w-4xl items-center gap-1" role="search" @submit.prevent="stepMatch(1)" @keydown.esc="searchOpen = false">
        <UInput
          ref="finder"
          v-model="search"
          type="search"
          size="sm"
          icon="i-lucide-search"
          placeholder="Find in conversation"
          aria-label="Find in conversation"
          class="min-w-0 flex-1"
          :ui="{ base: 'rounded-lg bg-(--eve-composer)' }"
        />
        <span v-if="search.trim()" aria-live="polite" class="shrink-0 px-1.5 text-xs text-muted">
          {{ matches.length ? `${matchIndex + 1} / ${matches.length}` : 'No matches' }}
        </span>
        <UButton type="button" size="xs" icon="i-lucide-chevron-up" variant="ghost" color="neutral" aria-label="Previous match" :disabled="!matches.length" @click="stepMatch(-1)" />
        <UButton type="button" size="xs" icon="i-lucide-chevron-down" variant="ghost" color="neutral" aria-label="Next match" :disabled="!matches.length" @click="stepMatch(1)" />
        <UButton type="button" size="xs" icon="i-lucide-x" variant="ghost" color="neutral" aria-label="Close search" @click="searchOpen = false" />
      </form>
    </div>

    <div ref="viewport" class="min-h-0 flex-1 overflow-y-auto overscroll-contain" @scroll.passive="updateScroll">
      <div class="mx-auto flex min-h-full w-full max-w-4xl flex-col px-3 pt-3 pb-4 sm:px-6 sm:pt-5 sm:pb-6">
        <UChatMessages
          v-if="!startOpen && (messages.length || isBusy)"
          :messages="messages"
          :status="status"
          :should-auto-scroll="true"
          :should-scroll-to-bottom="true"
          :auto-scroll="false"
          :ui="{ root: 'gap-0 px-0 [&>article]:last-of-type:min-h-0' }"
          :assistant="{
            side: 'left',
            variant: 'naked',
            ui: {
              root: 'scroll-mt-3',
              container: 'gap-0 pb-7',
              body: 'w-full',
              content: 'w-full space-y-2',
              actions: 'eve-actions bottom-0.5 left-0 flex items-center gap-0.5',
            },
          }"
          :user="{
            side: 'right',
            variant: 'naked',
            ui: {
              root: 'scroll-mt-3',
              container: 'justify-end ms-auto max-w-[88%] sm:max-w-[78%] gap-0 pb-6',
              body: 'max-w-full',
              content: 'rounded-2xl bg-elevated px-3.5 py-2 text-[15px] leading-relaxed text-highlighted space-y-1.5',
              actions: 'eve-actions bottom-0 right-0 flex items-center gap-0.5',
            },
          }"
          class="min-w-0"
        >
          <template #indicator>
            <ChatActivityIndicator />
          </template>

          <template #content="{ message }">
            <div
              :data-message-id="message.id"
              class="min-w-0 wrap-anywhere"
              :class="activeMatch === message.id ? 'rounded-xl ring-2 ring-(--eve-accent) ring-offset-4 ring-offset-default' : ''"
            >
              <div
                v-if="isSms(message)"
                class="mb-1 inline-flex items-center gap-1 text-[11px] font-medium text-muted"
              >
                <UIcon name="i-lucide-smartphone" class="size-3" />
                <span>SMS</span>
              </div>
              <ChatMessageContentEve
                :message="message"
                :status="status"
                :is-last="message.id === messages.at(-1)?.id"
                :can-respond="!isBusy"
                @input-responses="handleInputResponses"
              />
            </div>
          </template>

          <template #actions="{ message }">
            <template v-if="textOf(message) && (message.id !== messages.at(-1)?.id || !isBusy)">
              <UTooltip :text="copied === message.id ? 'Copied' : 'Copy'">
                <UButton
                  type="button"
                  variant="ghost"
                  color="neutral"
                  size="xs"
                  :icon="copied === message.id ? 'i-lucide-check' : 'i-lucide-copy'"
                  :aria-label="copied === message.id ? 'Copied' : 'Copy message'"
                  class="text-muted hover:text-highlighted"
                  @click="copyMessage(message)"
                />
              </UTooltip>
              <template v-if="message.role === 'assistant'">
                <UTooltip v-for="vote in voteOptions" :key="vote" :text="vote === 1 ? 'Good reply' : 'Bad reply'">
                  <UButton
                    type="button"
                    size="xs"
                    :variant="votes[messageKey(message)] === vote ? 'soft' : 'ghost'"
                    :color="votes[messageKey(message)] === vote ? (vote === 1 ? 'success' : 'error') : 'neutral'"
                    :icon="vote === 1 ? 'i-lucide-thumbs-up' : 'i-lucide-thumbs-down'"
                    :aria-label="vote === 1 ? 'Good reply' : 'Bad reply'"
                    :aria-pressed="votes[messageKey(message)] === vote"
                    :disabled="!!votesError || votePending.has(messageKey(message))"
                    class="text-muted hover:text-highlighted"
                    @click="voteFor(message, vote)"
                  />
                </UTooltip>
                <UTooltip v-if="canRegenerate(message)" text="Regenerate">
                  <UButton
                    type="button"
                    variant="ghost"
                    color="neutral"
                    size="xs"
                    icon="i-lucide-rotate-cw"
                    aria-label="Regenerate reply"
                    :loading="regenerating === message.id"
                    :disabled="isBusy || !!regenerating || submitting || dictating"
                    class="text-muted hover:text-highlighted"
                    @click="regenerateReply(message)"
                  />
                </UTooltip>
              </template>
            </template>
          </template>
        </UChatMessages>

        <section v-else class="mx-auto my-auto w-full max-w-2xl px-1 py-8 text-center sm:py-12" aria-labelledby="chat-welcome-title">
          <div class="inline-flex items-center justify-center text-(--eve-accent)" aria-hidden="true">
            <UIcon name="i-lucide-sparkle" class="size-7" />
          </div>
          <h1 id="chat-welcome-title" class="mt-3 font-serif text-3xl font-normal tracking-[-0.02em] text-highlighted sm:text-[2.6rem] sm:leading-tight">
            {{ greeting }}
          </h1>
          <div class="mt-6 flex flex-wrap items-center justify-center gap-2">
            <button
              v-for="starter in starters"
              :key="starter.label"
              type="button"
              class="inline-flex items-center gap-1.5 rounded-full border border-default bg-(--eve-composer) px-3.5 py-1.5 text-sm text-toned transition-colors hover:border-accented hover:text-highlighted disabled:opacity-50"
              :disabled="dictating"
              @click="chooseStarter(starter.prompt)"
            >
              <UIcon :name="starter.icon" class="size-3.5 text-muted" />
              <span>{{ starter.label }}</span>
            </button>
          </div>
          <UButton
            v-if="startOpen && messages.length"
            type="button"
            label="Back to conversation"
            icon="i-lucide-arrow-left"
            variant="ghost"
            color="neutral"
            size="sm"
            class="mt-5 text-muted hover:text-highlighted"
            @click="startOpen = false"
          />
        </section>
      </div>
    </div>

    <div class="relative shrink-0 bg-linear-to-t from-default via-default/95 to-transparent px-3 pb-[max(0.75rem,env(safe-area-inset-bottom))] pt-2 sm:px-6 sm:pb-4">
      <UButton
        v-if="!atLatest && !startOpen && messages.length"
        type="button"
        color="neutral"
        variant="outline"
        size="xs"
        icon="i-lucide-arrow-down"
        aria-label="Jump to latest message"
        class="absolute -top-10 left-1/2 size-8 -translate-x-1/2 justify-center rounded-full border-default bg-(--eve-composer) text-toned shadow-sm hover:text-highlighted"
        @click="jumpToLatest()"
      />

      <div class="mx-auto w-full max-w-4xl space-y-2">
        <AgentAuthorizationRequest
          v-for="challenge in pendingChallenges"
          :key="`pending-${challenge.name}`"
          :challenge="challenge"
        />
        <AgentAuthorizationRequest
          v-for="challenge in failedChallenges"
          :key="`failed-${challenge.name}`"
          :challenge="challenge"
        />

        <input ref="photosInput" type="file" :accept="PHOTO_ACCEPT" multiple class="hidden" @change="onPick">
        <input ref="cameraInput" type="file" accept="image/*" capture="environment" class="hidden" @change="onPick">
        <input ref="filesInput" type="file" :accept="FILE_ACCEPT" multiple class="hidden" @change="onPick">

        <div v-if="attachmentError || actionError || chatError" role="alert" class="flex items-start gap-2 rounded-xl border border-error/25 bg-(--eve-composer) px-3 py-2 text-xs text-error">
          <UIcon name="i-lucide-circle-alert" class="mt-0.5 size-3.5 shrink-0" />
          <p>{{ attachmentError || actionError?.message || chatError?.message }}</p>
        </div>

        <UChatPrompt
          ref="composer"
          v-model="input"
          :disabled="submitting || dictating"
          :maxlength="MAX_CHAT_TEXT_LENGTH"
          :rows="1"
          :maxrows="8"
          :autofocus="false"
          variant="naked"
          placeholder="Message Eve…"
          aria-label="Message Eve"
          class="eve-composer rounded-2xl bg-(--eve-composer) px-3 pt-2.5 pb-2 shadow-(--eve-shadow) ring-1 ring-(--eve-composer-ring) transition-[box-shadow,ring-color] focus-within:ring-(--eve-composer-focus)"
          :ui="{
            root: 'gap-1.5',
            base: 'px-1 py-0.5 text-[15px] leading-relaxed text-highlighted placeholder:text-dimmed',
            footer: 'pt-1',
          }"
          @submit="handleSubmit"
          @keydown.enter="sendAttachmentOnly"
          @paste="onPaste"
        >
          <template v-if="attachments.length" #header>
            <ul aria-label="Draft attachments" class="flex w-full flex-wrap gap-1.5 pb-1">
              <li
                v-for="file in attachments"
                :key="file.id"
                class="flex min-w-0 max-w-full items-center gap-1.5 rounded-lg border border-default bg-muted py-1 ps-1 pe-1.5"
              >
                <img
                  v-if="file.mediaType.startsWith('image/')"
                  :src="file.data"
                  alt=""
                  class="size-8 rounded-md object-cover"
                >
                <span v-else class="grid size-8 shrink-0 place-items-center rounded-md bg-elevated">
                  <UIcon name="i-lucide-file-text" class="size-4 text-muted" />
                </span>
                <span :title="file.filename" class="max-w-32 truncate text-xs font-medium text-default sm:max-w-44">
                  {{ file.filename }}
                </span>
                <UButton
                  type="button"
                  icon="i-lucide-x"
                  variant="ghost"
                  color="neutral"
                  size="xs"
                  :aria-label="`Remove ${file.filename}`"
                  @click="removeAttachment(file.id)"
                />
              </li>
            </ul>
          </template>

          <template #footer>
            <div class="flex min-w-0 flex-1 items-center gap-1.5">
              <UDropdownMenu :items="attachmentOptions" :content="{ align: 'start', side: 'top', sideOffset: 8 }">
                <UTooltip text="Attach photos or files">
                  <UButton
                    type="button"
                    icon="i-lucide-plus"
                    color="neutral"
                    variant="ghost"
                    size="sm"
                    aria-label="Add attachment"
                    :disabled="preparingFiles || submitting || dictating"
                    class="size-8 justify-center rounded-lg text-muted hover:text-highlighted"
                  />
                </UTooltip>
              </UDropdownMenu>
              <span v-if="preparingFiles" role="status" class="text-xs text-muted">Preparing…</span>

              <div
                v-show="dictating || (!isBusy && !(status === 'error' && !hasDraft))"
                class="ms-auto flex items-center"
                :class="{ 'min-w-0 flex-1': dictating }"
              >
                <ChatDictation
                  v-model:active="dictating"
                  :disabled="preparingFiles || submitting || !!regenerating || isBusy"
                  @transcript="insertTranscript"
                />
              </div>

              <UChatPromptSubmit
                v-if="!dictating && (isBusy || (status === 'error' && !hasDraft))"
                :status="status"
                size="sm"
                :aria-label="isBusy ? 'Stop reply' : 'Retry message'"
                class="ms-auto size-8 shrink-0 justify-center rounded-full"
                :class="isBusy ? 'bg-inverted text-inverted hover:opacity-90' : ''"
                @stop="cancel()"
                @reload="retryLast"
              />
              <UButton
                v-else-if="!dictating"
                :type="input.trim() ? 'submit' : 'button'"
                size="sm"
                icon="i-lucide-arrow-up"
                aria-label="Send message"
                title="Send message"
                color="neutral"
                variant="solid"
                :loading="submitting"
                :disabled="!canSend"
                class="eve-send size-8 shrink-0 justify-center rounded-full"
                @click="!input.trim() && handleSubmit()"
              />
            </div>
          </template>
        </UChatPrompt>
      </div>
    </div>
  </div>
</template>

<style scoped>
.eve-chat :deep(.eve-actions) {
  opacity: 0;
  transition: opacity 140ms ease-out;
}

.eve-chat :deep(.group\/message:hover .eve-actions),
.eve-chat :deep(.group\/message:focus-within .eve-actions) {
  opacity: 1;
}

@media (hover: none), (pointer: coarse) {
  .eve-chat :deep(.eve-actions) {
    opacity: 0.72;
  }
}

.eve-send:not(:disabled) {
  background: var(--eve-accent);
  color: #ffffff;
}

.eve-send:hover:not(:disabled) {
  background: var(--eve-accent-hover);
}

.eve-send:disabled {
  background: var(--ui-bg-elevated);
  color: var(--ui-text-dimmed);
  opacity: 0.85;
}
</style>
