<script setup>
/**
 * =====================================================================================
 * 【ファイル名】 RoutineControlBar.vue
 * 【アーキテクチャ上の位置づけ】 UI層（プレゼンテーションコンポーネント / ルーティン管理用コントロールバー）
 * =====================================================================================
 * 【実務における設計思想】
 * ルーティンテンプレート一覧の検索やカテゴリ絞り込みを行うためのコントロールパネルです。
 * TaskControlBar.vue とデザインや操作感を完全に統一し、スマホ表示時の折り返し崩れを防ぐ
 * 2列グリッド配置を採用しています。
 * Vue 3の v-model 双方向バインディング（update:searchQuery, update:selectedCategoryFilter）と
 * 新規作成モーダルの起動イベント（open-create-modal）を親へ正確に伝達します。
 */

import { categoryTree } from '@/Constants/task';

// --- プロパティの定義（親コンポーネントから受け取るデータ群） ---
defineProps({
    // 現在入力されている検索クエリ文字列（タスクのリアルタイム絞り込み検索に使用）
    searchQuery: String,
    // 現在選択されているカテゴリのフィルター条件（タスク一覧の絞り込み表示に使用）
    selectedCategoryFilter: String,
});

// 親コンポーネントへ双方向バインディング用およびアクションのイベントを発火
defineEmits([
    'update:searchQuery',          // 検索キーワードの双方向バインディング更新通知
    'update:selectedCategoryFilter', // カテゴリフィルターの双方向バインディング更新通知
    'open-create-modal',           // 新規作成モーダルの表示要求を親へ通知
]);
</script>

<template>
    <!-- 【UX設計】sticky追従のコントロールパネル（スクロールしても常に上部に固定） -->
    <div class="sticky top-[144px] z-30 bg-white/95 backdrop-blur-md border border-slate-200/85 rounded-2xl sm:rounded-3xl p-3 sm:p-4 my-2 shadow-md flex flex-col sm:flex-row items-center justify-between gap-2.5 sm:gap-3 transition-all">
        
        <!-- ─── 検索バー（リアルタイムキーワード絞り込み） ─── -->
        <div class="w-full sm:w-60 md:w-64 relative">
            <input 
                type="text" 
                :value="searchQuery" 
                @input="$emit('update:searchQuery', $event.target.value)"
                placeholder="ルーティン名で検索..." 
                class="w-full bg-slate-50 border border-slate-200 text-xs rounded-xl sm:rounded-2xl pl-8 sm:pl-9 pr-3 py-2 sm:py-2.5 text-slate-900 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500 transition shadow-inner"
            />
            <span class="absolute left-2.5 sm:left-3 top-2 sm:top-2.5 text-slate-400 text-xs">🔍</span>
        </div>

        <!-- ─── フィルター・操作ボタン群（スマホ: 均等2列グリッド / PC: 横一列Flex） ─── -->
        <div class="grid grid-cols-2 sm:flex sm:items-center gap-2 w-full sm:w-auto">
            
            <!-- 1. カテゴリフィルターセレクトボックス -->
            <select 
                :value="selectedCategoryFilter"
                @change="$emit('update:selectedCategoryFilter', $event.target.value)"
                class="w-full text-xs bg-slate-50 border border-slate-200 rounded-xl sm:rounded-2xl px-2 sm:pl-3 sm:pr-8 py-2 sm:py-2.5 text-slate-700 cursor-pointer shadow-inner whitespace-nowrap text-center sm:text-left truncate focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500 transition"
            >
                <option value="all">📁 すべてのカテゴリ</option>
                <option v-for="(cat, key) in categoryTree" :key="key" :value="key">
                    {{ cat.icon }} {{ cat.label }}
                </option>
            </select>

            <!-- 2. 新規ルーティン作成ボタン（RoutineManagerSection からの要求に対応） -->
            <button 
                @click="$emit('open-create-modal')"
                type="button"
                class="w-full sm:w-auto text-xs px-3 sm:px-4 py-2 sm:py-2.5 font-bold rounded-xl sm:rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white transition active:scale-95 shadow-xs cursor-pointer flex items-center justify-center gap-1.5 whitespace-nowrap"
            >
                <span>✨ 新規作成</span>
            </button>
        </div>
    </div>
</template>