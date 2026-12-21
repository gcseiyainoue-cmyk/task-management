<script setup>
/**
 * =====================================================================================
 * 【ファイル名】 RoutineListSection.vue
 * 【アーキテクチャ上の位置づけ】 フロントエンド層（Vue 3 SFC / ルーティンテンプレート一覧表示コンポーネント）
 * =====================================================================================
 * 【実務における設計思想】
 * 登録されているルーティンテンプレートの一覧をカード形式でリスト表示します。
 * 枠線は他の要素と揃えた通常の細さにしつつ、フォントの太さ（font-extrabold）や
 * シャープなモノトーンコントラスト（text-slate-950）によって、太い枠線に頼らず自然な存在感と強調を両立させています。
 */

import { categoryTree, priorityConfig } from '@/Constants/task';

// --- プロパティの定義（親コンポーネントから受け取るデータ群） ---
defineProps({
    // 登録されているルーティンテンプレートの配列（ルーティン一覧の表示や項目ごとの描画に使用）
    routineTemplates: Array,
    // ルーティンテンプレートの総件数（ヘッダーやカウンターでの件数表示に使用）
    totalCount: Number,
});

// 親コンポーネントへ発火する各種イベントの定義
const emit = defineEmits([
    'toggle', // ルーティンテンプレートの有効/停止状態の切り替えを親へ通知
    'edit',   // ルーティンテンプレートの編集モーダル表示を親へ通知
    'delete'  // ルーティンテンプレートの削除処理を親へ通知
]);

/**
 * カテゴリキーから対応するメタ情報（ラベル、アイコン、バッジスタイル）を取得する関数
 */
const getCategoryMeta = (catKey) => {
    return categoryTree[catKey] || { 
        label: catKey, 
        icon: '📂', 
        badgeClass: 'bg-slate-100 text-slate-700 border-slate-200' 
    };
};

/**
 * サブカテゴリキーから対応するメタ情報（ラベル、アイコン）を取得する関数
 */
const getSubCategoryMeta = (catKey, subKey) => {
    const category = categoryTree[catKey];
    if (!category || !category.items) return { label: subKey, icon: '📌' };
    const sub = category.items.find(item => item.key === subKey);
    return sub || { label: subKey, icon: '📌' };
};

/**
 * 優先度に応じたメタ情報（ラベル、バッジスタイル）を取得する関数
 */
const getPriorityMeta = (priority) => {
    return priorityConfig[priority] || priorityConfig.medium;
};

/**
 * 頻度タイプに応じた表示用メタ情報（ラベル、アイコン）を取得する関数
 */
const getFrequencyMeta = (routine) => {
    const type = routine.frequency_type || 'interval';

    if (type === 'day_of_week') {
        const days = ['日', '月', '火', '水', '木', '金', '土'];
        const dayName = days[routine.day_of_week] ?? '-';
        return { label: `毎週${dayName}曜`, icon: '📅' };
    } else {
        const daysCount = routine.interval_days ?? 1;
        return { label: `${daysCount}日ごと`, icon: '🔄' };
    }
};
</script>

<template>
    <div class="bg-white rounded-2xl sm:rounded-3xl border border-slate-200/80 p-4 sm:p-6 space-y-4 sm:space-y-5 shadow-xs">
        <!-- ─── ヘッダー領域（タイトルと全件数バッジ） ─── -->
        <div class="flex items-center justify-between border-b border-slate-100 pb-3.5">
            <div>
                <h3 class="text-sm sm:text-base font-bold text-slate-800 flex items-center gap-2">
                    <span class="p-1 rounded-lg bg-indigo-50 text-indigo-600 text-xs sm:text-sm">🔄</span> 
                    <span>ルーティンテンプレート管理</span>
                </h3>
                <p class="text-xs text-slate-500 mt-0.5">定期的に自動生成されるタスクのテンプレートを管理します。</p>
            </div>
            <span class="text-xs font-bold text-slate-600 bg-slate-100 px-3 py-1 rounded-full border border-slate-200/60 shrink-0">
                全 {{ totalCount }} 件
            </span>
        </div>

        <!-- ─── 該当データが空の場合の表示 ─── -->
        <div v-if="routineTemplates.length === 0" class="text-center py-12 text-slate-400 text-xs font-medium">
            条件に一致するルーティンテンプレートはありません。
        </div>

        <!-- ─── ルーティンテンプレート一覧 ─── -->
        <div v-else class="space-y-3">
            <div 
                v-for="routine in routineTemplates" 
                :key="routine.id" 
                :class="[
                    'group relative rounded-xl p-3.5 sm:p-4 transition-all duration-200 border flex flex-col gap-3 overflow-hidden transform-gpu',
                    routine.is_active 
                        ? 'bg-white border-slate-200/80 hover:border-slate-300 hover:shadow-2xs' 
                        : 'bg-slate-50/60 border-slate-200/60 opacity-75 hover:opacity-100'
                ]"
            >
                <!-- ─── 1. 上段エリア: ステータスバッジ + タスク名 + 削除ボタン ─── -->
                <div class="flex items-center justify-between gap-2.5 min-w-0 w-full">
                    <div class="flex items-center gap-2.5 min-w-0 flex-1">
                        <!-- 有効 / 停止中バッジ -->
                        <span 
                            :class="[
                                'shrink-0 inline-flex items-center px-2 py-0.5 rounded-md text-[10px] font-bold border whitespace-nowrap',
                                routine.is_active 
                                    ? 'bg-emerald-50 text-emerald-700 border-emerald-200' 
                                    : 'bg-slate-100 text-slate-500 border-slate-200'
                            ]"
                        >
                            {{ routine.is_active ? '✨ 有効' : '⏸ 停止中' }}
                        </span>

                        <!-- タスク名 -->
                        <span class="text-xs sm:text-sm font-bold leading-snug tracking-tight text-slate-800 break-words min-w-0 flex-1">
                            {{ routine.title }}
                        </span>
                    </div>

                    <!-- 右上固定の削除ボタン -->
                    <button 
                        @click.stop="$emit('delete', routine.id)"
                        class="text-slate-300 hover:text-rose-500 sm:opacity-0 sm:group-hover:opacity-100 transition p-1 cursor-pointer rounded hover:bg-slate-100 shrink-0"
                        title="ルーティンを削除"
                    >
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                        </svg>
                    </button>
                </div>

                <!-- ─── 2. 下段エリア: グリッドデザイン ─── -->
                <div class="grid grid-cols-2 sm:grid-cols-5 gap-2 text-[11px] font-medium text-slate-600 w-full">
                    <!-- 1. カテゴリ/サブカテゴリ -->
                    <div 
                        :class="[
                            'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition border col-span-2 sm:col-span-1',
                            getCategoryMeta(routine.category).badgeClass || 'bg-slate-100 text-slate-700 border-slate-200/50'
                        ]"
                    >
                        <span class="shrink-0">{{ getCategoryMeta(routine.category).icon || '📂' }}</span>
                        <span class="font-medium whitespace-nowrap overflow-x-auto no-scrollbar">
                            {{ getCategoryMeta(routine.category).label || '未分類' }}<span class="text-slate-300 mx-0.5">/</span>{{ getSubCategoryMeta(routine.category, routine.sub_category).label }}
                        </span>
                    </div>

                    <!-- 2. 優先度バッジ -->
                    <div 
                        :class="[
                            'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition border whitespace-nowrap col-span-1',
                            getPriorityMeta(routine.priority)?.badgeClass || priorityConfig.medium.badgeClass
                        ]"
                    >
                        <span class="shrink-0">⚡</span>
                        <span class="font-semibold">{{ getPriorityMeta(routine.priority)?.label }}</span>
                    </div>

                    <!-- 3. 生成頻度バッジ -->
                    <div class="h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg bg-indigo-50/70 text-indigo-700 border border-indigo-200/80 transition whitespace-nowrap font-semibold col-span-1">
                        <span class="shrink-0">{{ getFrequencyMeta(routine).icon }}</span>
                        <span>{{ getFrequencyMeta(routine).label }}</span>
                    </div>

                    <!-- 4. 停止 / 有効化 切り替えボタン（通常の細い枠線＋フォントの太さと高コントラストで自然に強調） -->
                    <button 
                        @click.stop="$emit('toggle', routine)"
                        :class="[
                            'h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg transition cursor-pointer border whitespace-nowrap font-extrabold col-span-1 active:scale-95 shadow-2xs',
                            routine.is_active 
                                ? 'bg-white text-slate-950 border-slate-400 hover:bg-slate-50' 
                                : 'bg-emerald-600 text-white border-emerald-600 hover:bg-emerald-700'
                        ]"
                    >
                        <span class="shrink-0">{{ routine.is_active ? '⏸' : '▶' }}</span>
                        <span>{{ routine.is_active ? '一時停止' : '有効化' }}</span>
                    </button>

                    <!-- 5. 編集ボタン（通常の細い枠線＋高コントラストのモノトーンで視認性を確保） -->
                    <button 
                        @click.stop="$emit('edit', routine)"
                        class="h-7 min-w-0 w-full inline-flex items-center justify-center gap-1 px-2 rounded-lg bg-white text-slate-950 border border-slate-400 hover:bg-slate-50 transition cursor-pointer font-extrabold whitespace-nowrap col-span-1 active:scale-95 shadow-2xs"
                    >
                        <span class="shrink-0">✏️</span>
                        <span>編集</span>
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* スクロールバー非表示用クラス */
.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>