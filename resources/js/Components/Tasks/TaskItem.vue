<script setup>
/**
 * =====================================================================================
 * 【ファイル名】 TaskItem.vue
 * 【アーキテクチャ上の位置づけ】 UI層（プレゼンテーションコンポーネント / 個別タスクカード）
 * =====================================================================================
 * 【実務における設計思想】
 * 各タスクの表示、インライン編集、完了/未完了の状態遷移アニメーション、一括選択モード時のチェック制御、
 * および各メタデータ（カテゴリ、重要度、期日、ルーティン状態）の変更メニュー呼び出しを担うコンポーネントです。
 * 
 * 下段メタデータ領域にはCSS Grid（スマホ: 2列×2行 / PC: 4列×1行）を採用。
 * テキストを省略（truncate）することなく、すべてのタスクカードで完璧に統一された均等レイアウトを実現しています。
 */

import { categoryTree, priorityConfig } from '@/Constants/task';
import { useTaskItem } from '@/Composables/useTaskItem';

// --- プロパティの定義（親コンポーネントから受け取るデータ群） ---
const props = defineProps({
    // 各タスクの詳細データオブジェクト
    task: Object,
    // 一括選択モードが有効かどうかを示すフラグ
    isSelectionMode: Boolean,
    // このタスクが現在選択されているかどうかを示すフラグ
    isSelected: Boolean,
    // このタスクがハイライト表示されるべきかどうかを示すフラグ
    isHighlighted: Boolean,
    // このタスクが点滅アニメーションの対象かどうかを示すフラグ
    isFlashing: Boolean,
});

// --- イベント定義（親やロジック層へ通知するアクション群） ---
const emit = defineEmits([
    'toggle',         // タスクの完了/未完了の切り替え通知
    'select',         // 一括選択モード時のチェック状態切り替え通知
    'delete',         // タスクの削除通知
    'update-title',   // インライン編集によるタイトル更新通知
    'open-menu',      // 各種メタデータ変更用メニュー（アクションモーダル）のオープン通知
    'action-handled'  // アクション処理完了の通知
]);

// --- ロジック層（useTaskItem）からの状態・操作関数のインポート ---
const {
    editingTaskId,
    editingTitle,
    isCompleting,
    isRestoring,
    startEdit,
    saveEdit,
    cancelEdit,
    handleCardClick,
    handleToggle,
    getSubCategoryMeta,
    getDueDateBadgeClass,
    formatCreatedAt,
} = useTaskItem(props, emit);
</script>

<template>
    <!-- 【動的クラス制御】選択状態、完了アニメーション、新着ハイライト、通常時などのUI状態に応じたスタイルを動的に切り替え -->
    <div 
        @click="handleCardClick"
        :class="[
            'group relative rounded-xl p-3.5 sm:p-4 transition-all duration-200 border flex flex-col gap-3 overflow-hidden transform-gpu',
            
            // 一括選択モード時のスタイル
            isSelectionMode && isSelected 
                ? 'bg-indigo-50/90 border-indigo-300 ring-1 ring-indigo-300 shadow-2xs cursor-pointer' 
                : '',
            isSelectionMode && !isSelected 
                ? 'bg-slate-50/50 border-slate-200/80 hover:bg-indigo-50/20 cursor-pointer' 
                : '',

            // 完了/復元アニメーション実行中の特殊ボーダー・リング
            isCompleting ? 'border-emerald-300/80 ring-2 ring-emerald-200/60 shadow-2xs' : '',
            isRestoring ? 'border-slate-300/80 ring-2 ring-slate-200/60 shadow-2xs' : '',

            // 新着タスクハイライト演出
            isHighlighted && isFlashing ? 'bg-amber-100/90 border-amber-400 animate-pulse shadow-md' : '',
            isHighlighted && !isFlashing ? 'bg-amber-50/90 border-amber-300 ring-1 ring-amber-200' : '',

            // 通常時（完了済みの場合は透明度を下げ、未完了時は標準表示）
            !isSelectionMode && !isCompleting && !isRestoring && !isHighlighted && task.is_completed 
                ? 'bg-slate-50/60 border-slate-200/60 opacity-70 hover:opacity-95' 
                : '',
            !isSelectionMode && !isCompleting && !isRestoring && !isHighlighted && !task.is_completed 
                ? 'bg-white border-slate-200/80 hover:border-slate-300 hover:shadow-2xs' 
                : ''
        ]"
    >
        <!-- ─── 1. タスク完了時の一連の演出オーバーレイ ─── -->
        <Transition
            enter-active-class="transition duration-300 ease-out"
            enter-from-class="opacity-0 scale-95"
            enter-to-class="opacity-100 scale-100"
            leave-active-class="transition duration-200 ease-in"
            leave-from-class="opacity-100 scale-100"
            leave-to-class="opacity-0 scale-95"
        >
            <div 
                v-if="isCompleting" 
                class="absolute inset-0 z-30 flex items-center justify-center bg-emerald-50/90 backdrop-blur-[1px] rounded-xl pointer-events-none border border-emerald-200 overflow-hidden"
            >
                <div class="absolute inset-0 bg-emerald-200/20 rounded-full animate-ripple"></div>
                <div class="relative z-10 flex items-center gap-2">
                    <div class="p-1 rounded-full bg-emerald-100 text-emerald-600 shadow-2xs">
                        <svg class="w-4 h-4 stroke-emerald-600" fill="none" stroke-width="3" viewBox="0 0 24 24">
                            <path class="animate-draw-check" stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5" />
                        </svg>
                    </div>
                    <span class="text-xs sm:text-sm font-bold text-emerald-800 tracking-wide animate-fade-slide">完了しました</span>
                </div>
            </div>
        </Transition>

        <!-- ─── 2. 未完了に戻した際の演出オーバーレイ ─── -->
        <Transition
            enter-active-class="transition duration-300 ease-out"
            enter-from-class="opacity-0 scale-95"
            enter-to-class="opacity-100 scale-100"
            leave-active-class="transition duration-200 ease-in"
            leave-from-class="opacity-100 scale-100"
            leave-to-class="opacity-0 scale-95"
        >
            <div 
                v-if="isRestoring" 
                class="absolute inset-0 z-30 flex items-center justify-center bg-slate-100/90 backdrop-blur-[1px] rounded-xl pointer-events-none border border-slate-200"
            >
                <div class="flex items-center gap-2">
                    <div class="p-1 rounded-full bg-slate-200 text-slate-600 animate-spin-reverse">
                        <svg class="w-4 h-4 text-slate-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 15L3 9m0 0l6-6M3 9h12a6 6 0 016 6v3" />
                        </svg>
                    </div>
                    <span class="text-xs sm:text-sm font-bold text-slate-700 tracking-wide">未完了に戻しました</span>
                </div>
            </div>
        </Transition>

        <!-- ─── 上段エリア: ステータスチェック + タイトル + 削除ボタン ─── -->
        <div class="flex items-start justify-between gap-2.5 min-w-0 w-full">
            <div class="flex items-start gap-2.5 min-w-0 flex-1">
                <!-- 一括選択モード時のチェックボックス -->
                <Transition name="fade">
                    <div v-if="isSelectionMode" class="flex items-center justify-center shrink-0 pt-0.5">
                        <input 
                            type="checkbox" 
                            :checked="isSelected"
                            @click.stop
                            @change="$emit('select', task.id)"
                            class="rounded border-indigo-300 text-indigo-600 focus:ring-indigo-500 h-4.5 w-4.5 cursor-pointer transition shrink-0"
                        />
                    </div>
                </Transition>

                <!-- 通常時の完了チェックボタン（円形トグル） -->
                <button 
                    v-if="!isSelectionMode"
                    @click.stop="handleToggle"
                    :disabled="isSelectionMode"
                    :title="task.is_completed ? 'クリックで未完了に戻す' : 'クリックでタスク完了にする'"
                    :class="[
                        'mt-0.5 w-5 h-5 rounded-full border-2 flex items-center justify-center transition-all shrink-0 cursor-pointer active:scale-90',
                        task.is_completed 
                            ? 'bg-emerald-500 border-emerald-500 text-white hover:bg-slate-600 hover:border-slate-600' 
                            : 'border-slate-300 text-transparent hover:border-emerald-500 hover:text-emerald-500 hover:bg-emerald-50/50'
                    ]"
                >
                    <svg class="w-3.5 h-3.5 stroke-current" fill="none" stroke-width="3.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5" />
                    </svg>
                </button>

                <!-- タスクタイトル領域 -->
                <div class="min-w-0 flex-1 pt-0.5">
                    <!-- 編集モード時のインライン入力フィールド -->
                    <div v-if="editingTaskId === task.id">
                        <input 
                            type="text" 
                            v-model="editingTitle" 
                            @keyup.enter="saveEdit(task)"
                            @keyup.esc="cancelEdit"
                            @blur="saveEdit(task)"
                            autofocus
                            class="w-full text-sm sm:text-base font-semibold border-b-2 border-indigo-500 py-0.5 px-1 text-slate-900 bg-white focus:outline-none"
                        />
                    </div>

                    <!-- 通常表示時のタイトル -->
                    <div 
                        v-else 
                        @click.stop="isSelectionMode ? handleCardClick() : startEdit(task)"
                        class="min-w-0"
                    >
                        <span :class="[
                            'text-sm sm:text-base font-bold leading-snug tracking-tight transition-colors duration-150 break-words cursor-pointer block',
                            (task.is_completed || isCompleting) && !isRestoring 
                                ? 'line-through text-slate-400' 
                                : 'text-slate-800 hover:text-indigo-600'
                        ]">
                            {{ task.title }}
                        </span>
                    </div>
                </div>
            </div>

            <!-- 右上固定の削除ボタン -->
            <button 
                @click.stop="$emit('delete', task)"
                class="text-slate-300 hover:text-rose-500 sm:opacity-0 sm:group-hover:opacity-100 transition p-1 cursor-pointer rounded hover:bg-slate-100 shrink-0"
                title="タスクを削除"
            >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                </svg>
            </button>
        </div>

        <!-- ─── 下段エリア: グリッドデザイン（スマホ: 2列×2行 / PC: 4列×1行） ─── -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 pl-7.5 text-[11px] font-medium text-slate-600 w-full">
            <!-- 1. カテゴリ変更ボタン -->
            <button 
                @click.stop="$emit('open-menu', task, 'category', $event)"
                class="h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg bg-slate-100 hover:bg-slate-200/80 text-slate-700 transition cursor-pointer border border-slate-200/50"
                title="カテゴリを変更"
            >
                <span class="shrink-0">{{ categoryTree[task.category]?.icon || '📥' }}</span>
                <span class="font-medium whitespace-nowrap overflow-x-auto no-scrollbar">
                    {{ categoryTree[task.category]?.label || '未分類' }}<span class="text-slate-400 mx-0.5">/</span>{{ getSubCategoryMeta(task.category, task.sub_category).label }}
                </span>
            </button>

            <!-- 2. 優先度変更ボタン -->
            <button 
                @click.stop="$emit('open-menu', task, 'priority', $event)"
                :class="[
                    'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition cursor-pointer border whitespace-nowrap',
                    priorityConfig[task.priority]?.badgeClass || priorityConfig.medium.badgeClass
                ]"
                title="優先度を変更"
            >
                <span class="shrink-0">⚡</span>
                <span class="font-semibold">{{ priorityConfig[task.priority]?.label }}</span>
            </button>

            <!-- 3. 期日変更ボタン -->
            <button 
                @click.stop="$emit('open-menu', task, 'due', $event)"
                :class="[
                    'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition cursor-pointer border whitespace-nowrap font-semibold',
                    getDueDateBadgeClass(task.due_date, task.is_completed)
                ]"
                title="期日を変更"
            >
                <span class="shrink-0">📅</span>
                <span>{{ task.due_date ? task.due_date : '期限なし' }}</span>
            </button>

            <!-- 4. ルーティン設定・状態バッジ（有効中・停止中・未設定を明確にカラー・アイコン分離） -->
            <button 
                @click.stop="$emit('open-menu', task, 'routine', $event)"
                :class="[
                    'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition cursor-pointer border whitespace-nowrap font-semibold',
                    task.routine_template_id && task.routine_template?.is_active === true
                        ? 'bg-emerald-50 text-emerald-700 border-emerald-200 hover:bg-emerald-100 shadow-2xs' 
                        : task.routine_template_id && task.routine_template?.is_active === false
                        ? 'bg-slate-100 text-slate-500 border-slate-200 hover:bg-slate-200'
                        : 'bg-slate-50 text-slate-400 border-slate-200/60 hover:bg-slate-100 hover:text-slate-600'
                ]"
                :title="task.routine_template_id ? (task.routine_template?.is_active === true ? 'ルーティン有効中' : 'ルーティン停止中') : 'タスクをルーティン化する'"
            >
                <span class="shrink-0">{{ task.routine_template_id ? (task.routine_template?.is_active ? '✨' : '⏸') : '➕' }}</span>
                <span>{{ task.routine_template_id ? (task.routine_template?.is_active ? 'ルーティン中' : '停止中') : 'ルーティン追加' }}</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
/* スクロールバー非表示用クラス（カテゴリ名が非常に長い場合の一時的な横スクロール制御用） */
.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}

/**
 * -------------------------------------------------------------------------------------
 * アニメーション定義
 * -------------------------------------------------------------------------------------
 */

/* 1. チェックマークの描画アニメーション */
@keyframes drawCheck {
    0% {
        stroke-dasharray: 30;
        stroke-dashoffset: 30;
    }
    100% {
        stroke-dasharray: 30;
        stroke-dashoffset: 0;
    }
}

/* 2. 完了波紋エフェクト */
@keyframes rippleEffect {
    0% {
        transform: scale(0.2);
        opacity: 0.8;
    }
    100% {
        transform: scale(2.5);
        opacity: 0;
    }
}

/* 3. 未完了に戻す時の逆回転アニメーション */
@keyframes spinReverse {
    0% {
        transform: rotate(180deg);
    }
    100% {
        transform: rotate(0deg);
    }
}

/* 4. テキストのフェードイン＆スライド演出 */
@keyframes fadeSlide {
    0% {
        opacity: 0;
        transform: translateY(4px);
    }
    100% {
        opacity: 1;
        transform: translateY(0);
    }
}

/* アニメーションクラスの割り当て */
.animate-draw-check {
    animation: drawCheck 0.5s cubic-bezier(0.65, 0, 0.45, 1) forwards 0.1s;
}

.animate-ripple {
    animation: rippleEffect 1.0s ease-out forwards;
}

.animate-spin-reverse {
    animation: spinReverse 0.4s ease-out forwards;
}

.animate-fade-slide {
    animation: fadeSlide 0.3s ease-out forwards;
}
</style>