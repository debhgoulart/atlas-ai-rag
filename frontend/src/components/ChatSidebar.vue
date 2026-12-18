<script setup lang="ts">
import { Plus, MessageSquare, Trash2, X } from "lucide-vue-next";
import type { ChatSession } from "@/types";

defineProps<{
  sessions: ChatSession[];
  activeSessionId: string | null;
  isLoading: boolean;
  isOpen: boolean;
}>();

const emit = defineEmits<{
  (e: "select", id: string): void;
  (e: "create"): void;
  (e: "delete", id: string): void;
  (e: "close"): void;
}>();

function handleDelete(e: Event, id: string) {
  e.stopPropagation();
  if (confirm("Deseja realmente apagar esta sessão de conversa?")) {
    emit("delete", id);
  }
}
</script>

<template>
  <!-- Mobile/Tablet Backdrop -->
  <Transition
    enter-active-class="transition-opacity duration-200 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition-opacity duration-150 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div
      v-if="isOpen"
      @click="emit('close')"
      class="fixed inset-0 z-40 bg-slate-900/50 dark:bg-black/75 backdrop-blur-xs lg:hidden"
      aria-hidden="true"
    ></div>
  </Transition>

  <!-- Sidebar / Off-canvas Drawer -->
  <aside
    id="chat-sessions-sidebar"
    :class="[
      'fixed inset-y-0 left-0 z-50 w-72 max-w-[85vw] flex flex-col shrink-0 bg-slate-50 dark:bg-black border-r border-slate-200 dark:border-zinc-850 transition-all duration-200 ease-out overflow-hidden',
      'lg:static lg:z-auto lg:h-full lg:bg-slate-50/70 lg:dark:bg-black',
      isOpen
        ? 'translate-x-0 shadow-2xl lg:shadow-none lg:w-72 lg:opacity-100'
        : '-translate-x-full lg:translate-x-0 lg:w-0 lg:border-r-0 lg:opacity-0 lg:pointer-events-none',
    ]"
    :aria-hidden="!isOpen"
  >
    <!-- Mobile Drawer Header -->
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200/80 dark:border-zinc-850 lg:hidden">
      <span class="text-sm font-semibold text-slate-900 dark:text-white">Conversas</span>
      <button
        @click="emit('close')"
        type="button"
        class="min-w-[40px] min-h-[40px] inline-flex items-center justify-center rounded-lg text-slate-500 hover:text-slate-900 hover:bg-slate-200/60 dark:text-zinc-400 dark:hover:text-white dark:hover:bg-zinc-900 transition-colors cursor-pointer"
        aria-label="Fechar menu de conversas"
      >
        <X class="w-5 h-5" />
      </button>
    </div>

    <!-- Top Action -->
    <div class="p-3 sm:p-4 border-b border-slate-200/80 dark:border-zinc-850">
      <button
        @click="emit('create')"
        type="button"
        class="w-full min-h-[42px] inline-flex items-center justify-center gap-2 px-3.5 py-2 rounded-xl bg-white dark:bg-zinc-900 hover:bg-slate-50 dark:hover:bg-zinc-850 border border-slate-200 dark:border-zinc-800 text-sm font-semibold text-slate-800 dark:text-white shadow-2xs hover:border-slate-300 dark:hover:border-zinc-700 transition-all cursor-pointer whitespace-nowrap"
      >
        <Plus class="w-4 h-4 text-indigo-600 dark:text-indigo-400 shrink-0" />
        <span>Nova Conversa</span>
      </button>
    </div>

    <!-- Sessions List -->
    <div class="flex-1 overflow-y-auto p-2 space-y-1">
      <div v-if="isLoading" class="p-4 text-xs text-slate-400 dark:text-zinc-500 text-center">
        Carregando conversas...
      </div>

      <div v-else-if="sessions.length === 0" class="p-6 text-center text-xs text-slate-400 dark:text-zinc-500">
        Nenhuma conversa criada nesta base ainda.
      </div>

      <div
        v-else
        v-for="session in sessions"
        :key="session.id"
        @click="emit('select', session.id)"
        role="button"
        tabindex="0"
        @keydown.enter.prevent="emit('select', session.id)"
        @keydown.space.prevent="emit('select', session.id)"
        :class="[
          'group flex items-center justify-between min-h-[44px] px-2.5 py-2 rounded-xl cursor-pointer text-sm transition-all border',
          activeSessionId === session.id
            ? 'bg-white dark:bg-zinc-900 border-indigo-200 dark:border-zinc-800 text-indigo-900 dark:text-indigo-300 shadow-2xs font-medium'
            : 'border-transparent hover:bg-slate-100/70 dark:hover:bg-zinc-950 text-slate-600 dark:text-zinc-400 hover:text-slate-900 dark:hover:text-white',
        ]"
      >
        <div class="flex items-center gap-2.5 min-w-0 flex-1 mr-1">
          <MessageSquare
            :class="[
              'w-4 h-4 shrink-0',
              activeSessionId === session.id ? 'text-indigo-600 dark:text-indigo-400' : 'text-slate-400 dark:text-zinc-500',
            ]"
          />
          <span class="truncate">{{ session.title || "Conversa sem título" }}</span>
        </div>

        <button
          @click="(e) => handleDelete(e, session.id)"
          type="button"
          class="opacity-100 lg:opacity-0 lg:group-hover:opacity-100 focus-visible:opacity-100 p-2 text-slate-400 hover:text-rose-600 dark:text-zinc-500 dark:hover:text-rose-400 rounded-lg transition-opacity cursor-pointer shrink-0"
          title="Excluir conversa"
          aria-label="Excluir conversa"
        >
          <Trash2 class="w-4 h-4" />
        </button>
      </div>
    </div>
  </aside>
</template>
