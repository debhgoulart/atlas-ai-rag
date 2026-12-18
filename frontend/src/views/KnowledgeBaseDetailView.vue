<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed, watch, nextTick } from "vue";
import { useRoute, RouterLink } from "vue-router";
import {
  ArrowLeft,
  Files,
  MessageSquare,
  BrainCircuit,
  Database,
  Info,
  PanelLeftOpen,
  PanelLeftClose,
  Plus,
} from "lucide-vue-next";
import { useKnowledgeBaseStore } from "@/stores/knowledgeBaseStore";
import { useChatStore } from "@/stores/chatStore";
import FileDropzone from "@/components/FileDropzone.vue";
import DocumentTable from "@/components/DocumentTable.vue";
import ChatSidebar from "@/components/ChatSidebar.vue";
import MessageBubble from "@/components/MessageBubble.vue";
import ChatInputBar from "@/components/ChatInputBar.vue";
import CitationModal from "@/components/CitationModal.vue";
import type { CitationItem } from "@/types";

const route = useRoute();
const kbStore = useKnowledgeBaseStore();
const chatStore = useChatStore();

const kbId = computed(() => route.params.id as string);
const activeTab = ref<"documents" | "chat">("documents");
const selectedCitation = ref<CitationItem | null>(null);
const messageContainer = ref<HTMLDivElement | null>(null);

const DESKTOP_BREAKPOINT = 1024;
const isDesktopViewport = () =>
  typeof window !== "undefined" ? window.innerWidth >= DESKTOP_BREAKPOINT : true;

const lastIsDesktop = ref<boolean>(isDesktopViewport());
const isSidebarOpen = ref<boolean>(lastIsDesktop.value);

function handleResize() {
  const desktop = isDesktopViewport();
  if (desktop !== lastIsDesktop.value) {
    lastIsDesktop.value = desktop;
    isSidebarOpen.value = desktop;
  }
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === "Escape") {
    if (selectedCitation.value) {
      selectedCitation.value = null;
      return;
    }
    if (isSidebarOpen.value && !isDesktopViewport()) {
      isSidebarOpen.value = false;
    }
  }
}

function toggleSidebar() {
  isSidebarOpen.value = !isSidebarOpen.value;
}

onMounted(async () => {
  window.addEventListener("resize", handleResize);
  window.addEventListener("keydown", handleKeydown);

  if (kbId.value) {
    await kbStore.selectKnowledgeBase(kbId.value);
    await chatStore.fetchSessions(kbId.value);
  }
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
  window.removeEventListener("keydown", handleKeydown);
});

watch(
  () => chatStore.currentSession?.messages.length,
  async () => {
    await nextTick();
    scrollToBottom();
  }
);

function scrollToBottom() {
  if (messageContainer.value) {
    messageContainer.value.scrollTop = messageContainer.value.scrollHeight;
  }
}

async function handleUpload(file: File) {
  await kbStore.uploadDocument(kbId.value, file);
}

async function handleDeleteDocument(docId: string) {
  if (confirm("Deseja realmente excluir este documento e todos os seus chunks vetoriais?")) {
    await kbStore.deleteDocument(kbId.value, docId);
  }
}

async function handleSendMessage(content: string) {
  await chatStore.sendMessage(kbId.value, content);
}

async function handleSelectSession(sessionId: string) {
  await chatStore.selectSession(kbId.value, sessionId);
  if (!isDesktopViewport()) {
    isSidebarOpen.value = false;
  }
}

async function handleCreateSession() {
  await chatStore.createSession(kbId.value);
  if (!isDesktopViewport()) {
    isSidebarOpen.value = false;
  }
}

async function handleDeleteSession(sessionId: string) {
  await chatStore.deleteSession(kbId.value, sessionId);
}
</script>

<template>
  <div class="flex-1 flex flex-col h-[calc(100dvh-64px)] overflow-hidden">
    <!-- Base Not Found State -->
    <div
      v-if="!kbStore.isLoading && !kbStore.currentKnowledgeBase"
      class="flex-1 flex flex-col items-center justify-center p-8 text-center"
    >
      <div class="w-16 h-16 rounded-2xl bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800/60 flex items-center justify-center text-amber-600 dark:text-amber-400 mb-4">
        <Database class="w-8 h-8" />
      </div>
      <h2 class="text-lg font-bold text-slate-900 dark:text-white mb-2">
        Base de Conhecimento não encontrada
      </h2>
      <p class="text-sm text-slate-500 dark:text-zinc-400 max-w-md mb-6">
        Esta base de conhecimento não existe mais no banco de dados (pode ter sido excluída ou reiniciada ao rodar a sanitização do banco).
      </p>
      <RouterLink
        to="/"
        class="inline-flex items-center gap-2 px-4 py-2 text-sm font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-xl transition-colors shadow-xs"
      >
        <ArrowLeft class="w-4 h-4" />
        <span>Ir para o Dashboard de Bases</span>
      </RouterLink>
    </div>

    <!-- Normal Loaded State -->
    <template v-else>
      <!-- Subheader: Navigation & Title -->
      <div class="bg-white dark:bg-black border-b border-slate-200 dark:border-zinc-850 px-3 sm:px-6 py-2.5 sm:py-3.5 flex flex-wrap items-center justify-between gap-2.5 sm:gap-4 shrink-0 transition-colors">
      <div class="flex items-center gap-2.5 sm:gap-3 min-w-0 flex-1">
        <RouterLink
          to="/"
          class="p-2 text-slate-400 hover:text-slate-700 hover:bg-slate-100 dark:text-zinc-400 dark:hover:text-white dark:hover:bg-zinc-900 rounded-lg transition-colors cursor-pointer shrink-0"
          title="Voltar para as bases"
          aria-label="Voltar para as bases"
        >
          <ArrowLeft class="w-5 h-5" />
        </RouterLink>

        <div class="min-w-0">
          <h1 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white truncate">
            {{ kbStore.currentKnowledgeBase?.name || "Carregando Base..." }}
          </h1>
          <p class="text-xs text-slate-500 dark:text-zinc-400 line-clamp-1">
            {{ kbStore.currentKnowledgeBase?.description || "Base de conhecimento sem descrição." }}
          </p>
        </div>
      </div>

      <!-- Tab Switcher -->
      <div class="flex items-center w-full sm:w-auto bg-slate-100 dark:bg-zinc-900 p-1 rounded-xl border border-slate-200 dark:border-zinc-800 transition-colors">
        <button
          @click="activeTab = 'documents'"
          :class="[
            'flex-1 sm:flex-initial justify-center flex items-center gap-1.5 sm:gap-2 px-3 sm:px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all cursor-pointer whitespace-nowrap',
            activeTab === 'documents'
              ? 'bg-white dark:bg-black text-indigo-600 dark:text-indigo-400 shadow-2xs'
              : 'text-slate-600 hover:text-slate-900 dark:text-zinc-400 dark:hover:text-white',
          ]"
        >
          <Files class="w-4 h-4 shrink-0" />
          <span>Documentos ({{ kbStore.documents.length }})</span>
        </button>

        <button
          @click="activeTab = 'chat'"
          :class="[
            'flex-1 sm:flex-initial justify-center flex items-center gap-1.5 sm:gap-2 px-3 sm:px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all cursor-pointer whitespace-nowrap',
            activeTab === 'chat'
              ? 'bg-white dark:bg-black text-indigo-600 dark:text-indigo-400 shadow-2xs'
              : 'text-slate-600 hover:text-slate-900 dark:text-zinc-400 dark:hover:text-white',
          ]"
        >
          <MessageSquare class="w-4 h-4 shrink-0" />
          <span>Chat Inteligente</span>
        </button>
      </div>
    </div>

    <!-- Tab 1: Documents & Ingestion View -->
    <div
      v-if="activeTab === 'documents'"
      class="flex-1 overflow-y-auto p-4 sm:p-6 lg:p-8 max-w-6xl mx-auto w-full space-y-6"
    >
      <!-- Upload Dropzone -->
      <div>
        <h2 class="text-sm font-semibold text-slate-800 dark:text-zinc-200 mb-2">Enviar Documentos</h2>
        <FileDropzone
          :is-uploading="kbStore.isUploading"
          @upload="handleUpload"
        />
      </div>

      <!-- Document Table -->
      <div>
        <h2 class="text-sm font-semibold text-slate-800 dark:text-zinc-200 mb-2">Documentos Ingeridos</h2>
        <DocumentTable
          :documents="kbStore.documents"
          @delete="handleDeleteDocument"
        />
      </div>
    </div>

    <!-- Tab 2: Conversational RAG Chat View -->
    <div v-else class="flex-1 flex overflow-hidden relative min-w-0">
      <!-- Sessions Sidebar (Collapsible on Desktop, Slide-over Drawer on Mobile/Tablet) -->
      <ChatSidebar
        :sessions="chatStore.sessions"
        :active-session-id="chatStore.currentSession?.id || null"
        :is-loading="chatStore.isLoadingSessions"
        :is-open="isSidebarOpen"
        @select="handleSelectSession"
        @create="handleCreateSession"
        @delete="handleDeleteSession"
        @close="isSidebarOpen = false"
      />

      <!-- Chat Dialogue Area -->
      <div class="flex-1 min-w-0 flex flex-col bg-slate-50/50 dark:bg-black h-full overflow-hidden transition-colors">
        <!-- Chat Action Bar (Toggle Conversations Menu + Quick New Chat on Mobile) -->
        <div class="px-3 sm:px-6 py-2 border-b border-slate-200/80 dark:border-zinc-850 bg-white/80 dark:bg-black/80 flex items-center justify-between gap-2 shrink-0">
          <div class="flex items-center gap-2 min-w-0">
            <button
              @click="toggleSidebar"
              type="button"
              :aria-expanded="isSidebarOpen"
              aria-controls="chat-sessions-sidebar"
              :aria-label="isSidebarOpen ? 'Ocultar menu de conversas' : 'Abrir menu de conversas'"
              class="min-h-[38px] inline-flex items-center gap-2 px-2.5 py-1.5 rounded-lg text-xs font-semibold text-slate-700 hover:text-indigo-600 bg-slate-100/80 hover:bg-slate-200/70 dark:text-zinc-200 dark:hover:text-white dark:bg-zinc-900 dark:hover:bg-zinc-800 border border-slate-200/80 dark:border-zinc-800 transition-colors cursor-pointer shrink-0"
            >
              <PanelLeftClose v-if="isSidebarOpen" class="w-4 h-4" />
              <PanelLeftOpen v-else class="w-4 h-4" />
              <span>Conversas</span>
            </button>

            <span class="text-xs font-medium text-slate-500 dark:text-zinc-400 truncate">
              {{ chatStore.currentSession?.title || "Nova conversa" }}
            </span>
          </div>

          <button
            @click="handleCreateSession"
            type="button"
            class="lg:hidden min-h-[38px] inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-semibold text-indigo-600 dark:text-indigo-400 bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-950/50 dark:hover:bg-indigo-950 border border-indigo-200/80 dark:border-indigo-800/60 transition-colors cursor-pointer shrink-0"
            aria-label="Iniciar nova conversa"
          >
            <Plus class="w-3.5 h-3.5" />
            <span>Nova</span>
          </button>
        </div>

        <!-- Messages Stream -->
        <div
          ref="messageContainer"
          class="flex-1 overflow-y-auto px-3 py-4 sm:p-6 flex flex-col"
        >
          <!-- Empty State: No messages yet -->
          <div
            v-if="!chatStore.currentSession?.messages || chatStore.currentSession.messages.length === 0"
            class="m-auto text-center max-w-md p-6 sm:p-8"
          >
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-indigo-600 to-violet-600 text-white flex items-center justify-center mx-auto mb-4 shadow-md shadow-indigo-500/20">
              <BrainCircuit class="w-7 h-7" />
            </div>
            <h3 class="text-base font-bold text-slate-900 dark:text-white mb-1">
              Como posso ajudar com esta base de conhecimento?
            </h3>
            <p class="text-xs text-slate-500 dark:text-zinc-400 mb-4 leading-relaxed">
              Faça perguntas sobre o conteúdo dos documentos que você enviou. Respostas serão sintetizadas pelo Gemini e fundamentadas com citações das fontes.
            </p>

            <div v-if="kbStore.documents.length === 0" class="p-3 bg-amber-50 border border-amber-200 rounded-xl text-xs text-amber-800 dark:bg-amber-950/40 dark:border-amber-800/60 dark:text-amber-300 flex items-center gap-2">
              <Info class="w-4 h-4 shrink-0 text-amber-500 dark:text-amber-400" />
              <span>Aviso: Nenhum documento ingerido nesta base. Envie arquivos na aba "Documentos" primeiro!</span>
            </div>
          </div>

          <!-- Message Bubbles -->
          <div v-else class="space-y-2 max-w-4xl mx-auto w-full">
            <MessageBubble
              v-for="msg in chatStore.currentSession.messages"
              :key="msg.id"
              :message="msg"
              @open-citation="selectedCitation = $event"
            />

            <!-- Thinking Pulse -->
            <div
              v-if="chatStore.isThinking"
              class="flex items-center gap-3 my-4 mr-auto max-w-md animate-in fade-in"
            >
              <div class="bg-white dark:bg-zinc-950 border border-slate-200/90 dark:border-zinc-800 rounded-2xl px-4 py-3 text-xs text-slate-500 dark:text-zinc-400 flex items-center gap-2 shadow-xs">
                <span class="flex gap-1">
                  <span class="w-1.5 h-1.5 rounded-full bg-indigo-500 animate-bounce"></span>
                  <span class="w-1.5 h-1.5 rounded-full bg-indigo-500 animate-bounce [animation-delay:0.2s]"></span>
                  <span class="w-1.5 h-1.5 rounded-full bg-indigo-500 animate-bounce [animation-delay:0.4s]"></span>
                </span>
                <span>Buscando no pgvector e sintetizando resposta...</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Chat Input Bar -->
        <ChatInputBar
          :is-thinking="chatStore.isThinking"
          @send="handleSendMessage"
        />
      </div>
    </div>

    <!-- Citation Modal/Drawer -->
    <CitationModal
      :citation="selectedCitation"
      @close="selectedCitation = null"
    />
    </template>
  </div>
</template>
