<script setup>
import { computed, nextTick, onUnmounted, ref, watch } from 'vue';
import { ChevronRight, Ellipsis, FileText, Folder, FolderInput, FolderPlus, Pencil, Plus, Search, Trash2, UserPlus, X } from 'lucide-vue-next';
import { authFetch } from '@/utils/authFetch';
import { useToast } from 'vue-toastification';
import GroupDelete from './GroupDelete.vue';
import UserAuth from './UserAuth.vue';

const RECENT_LIMIT = 5;
const RECENT_STORAGE_PREFIX = 'extraRecentGroups';

const props = defineProps({
  companyOptions: {
    type: Array,
    required: true,
  },
  companyNameToEnum: {
    type: Object,
    required: true,
  },
  groups: {
    type: Array,
    required: true,
  },
  selectedCompany: {
    type: String,
    default: '',
  },
  selectedGroup: {
    type: [String, Number],
    default: '',
  },
  fileSearchGroups: {
    type: Array,
    default: () => [],
  },
  isFileSearchLoading: {
    type: Boolean,
    default: false,
  },
  groupHasUnreadChangesById: {
    type: Object,
    default: () => ({}),
  },
});

const emit = defineEmits([
  'update:selectedCompany',
  'update:selectedGroup',
  'company-change',
  'group-created',
  'group-deleted',
  'search-change',
  'file-search-group-selected',
]);

const toast = useToast();
const groupUrl = `${import.meta.env.VITE_GROUP_API_URL}`;

const searchQuery = ref('');
const newGroupName = ref('');
const isCreating = ref(false);
const sidebarWidth = ref(288);
const sidebarRef = ref(null);
const recentGroupsByCompany = ref(loadRecentGroups());
const expandedIds = ref(new Set());
const folderAction = ref(null);
const folderActionValue = ref('');
const folderActionError = ref('');
const folderActionBusy = ref(false);
const draggedFolder = ref(null);
const highlightedDestination = ref(null);
let isResizing = false;

const companyEntries = computed(() => {
  return props.companyOptions.map((name) => ({
    name,
    value: props.companyNameToEnum[name],
  }));
});

const groups = computed(() => props.groups.filter((group) => group.company === props.selectedCompany));
const groupsById = computed(() => new Map(groups.value.map((group) => [String(group.id), group])));

function ancestors(group) {
  const parents = [];
  const visited = new Set([String(group.id)]);
  let parent = groupsById.value.get(String(group.parent_id));
  while (parent && !visited.has(String(parent.id))) {
    visited.add(String(parent.id));
    parents.unshift(parent);
    parent = groupsById.value.get(String(parent.parent_id));
  }
  return parents;
}

function folderPath(group) {
  return [...ancestors(group), group].map(({ name }) => name).join(' › ');
}

const moveTargets = computed(() => {
  const source = folderAction.value?.group;
  if (!source) return [];
  return treeRows(true).filter((group) =>
    group.can_create_child &&
    !isSameGroup(group.id, source.id) &&
    !ancestors(group).some((parent) => isSameGroup(parent.id, source.id)),
  );
});

const movePath = computed(() => {
  if (folderAction.value?.kind !== 'move' || folderActionValue.value === undefined) return '';
  const parent = groupsById.value.get(folderActionValue.value);
  return [parent ? folderPath(parent) : '회사 최상위', folderAction.value.group.name].join(' › ');
});

function openFolderAction(kind, group, parentId) {
  folderAction.value = { kind, group, company: props.selectedCompany };
  folderActionValue.value = kind === 'rename' ? group.name : kind === 'child' ? '' : parentId;
  folderActionError.value = '';
  nextTick(() => document.getElementById('folder-action-value')?.focus());
}

function startFolderDrag(event, group) {
  draggedFolder.value = group;
  event.dataTransfer.effectAllowed = 'move';
  event.dataTransfer.setData('application/x-work-folder', String(group.id));
}

function endFolderDrag() {
  draggedFolder.value = null;
  highlightedDestination.value = null;
}

function canDropFolder(target) {
  const source = draggedFolder.value;
  if (!source || folderActionBusy.value) return false;
  if (!target) return source.can_move_to_root && source.has_parent;
  return target.can_create_child &&
    !isSameGroup(target.id, source.parent_id) &&
    !isSameGroup(target.id, source.id) &&
    !ancestors(target).some((parent) => isSameGroup(parent.id, source.id));
}

function handleFolderDragOver(event, target) {
  if (!canDropFolder(target)) return;
  event.preventDefault();
  event.dataTransfer.dropEffect = 'move';
  highlightedDestination.value = String(target?.id ?? '');
}

function handleFolderDrop(event, target) {
  if (!canDropFolder(target)) return;
  event.preventDefault();
  openFolderAction('move', draggedFolder.value, String(target?.id ?? ''));
  endFolderDrag();
  saveFolderAction();
}

async function saveFolderAction() {
  const action = folderAction.value;
  if (!action || folderActionBusy.value) return;
  const { kind, group, company } = action;
  if (folderActionValue.value === undefined) return;
  const value = folderActionValue.value.trim();
  if (company !== props.selectedCompany) return;
  if (kind !== 'move' && !value) {
    folderActionError.value = '폴더 이름을 입력하세요.';
    return;
  }
  if (kind === 'move' && value === (group.parent_id == null && group.has_parent ? undefined : String(group.parent_id ?? ''))) {
    folderAction.value = null;
    endFolderDrag();
    return;
  }
  folderActionBusy.value = true;
  folderActionError.value = '';
  try {
    const creating = kind === 'child';
    const body = creating
      ? { name: value, company, parent_id: group.id }
      : kind === 'rename' ? { name: value } : { parent_id: value || null };
    const response = await authFetch(creating ? groupUrl : `${groupUrl}/${group.id}/folder`, {
      method: creating ? 'POST' : 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    });
    if (!response.ok) {
      folderActionError.value = response.status === 409
        ? '폴더 위치가 바뀌었거나 같은 위치에 동일한 이름의 폴더가 있습니다.'
        : '폴더를 저장하지 못했습니다. 권한과 위치를 확인하세요.';
      if (response.status === 409 && company === props.selectedCompany) emit('group-created');
      return;
    }
    const updated = await response.json();
    if (company === props.selectedCompany) {
      const parent = groupsById.value.get(String(updated.parent_id));
      if (parent) {
        expandedIds.value.add(String(parent.id));
        for (const ancestor of ancestors(parent)) expandedIds.value.add(String(ancestor.id));
      }
      emit('group-created');
      if (creating) selectGroup(updated);
    }
    if (folderAction.value === action) folderAction.value = null;
  } catch {
    folderActionError.value = '폴더를 저장하지 못했습니다. 다시 시도하세요.';
  } finally {
    folderActionBusy.value = false;
  }
}

const childrenByParent = computed(() => {
  const children = new Map();
  for (const group of groups.value) {
    const parentId = String(group.parent_id);
    const key = groupsById.value.has(parentId) ? parentId : null;
    if (!children.has(key)) children.set(key, []);
    children.get(key).push(group);
  }
  return children;
});

function toggleFolder(id) {
  const key = String(id);
  if (expandedIds.value.has(key)) expandedIds.value.delete(key);
  else expandedIds.value.add(key);
}

const selectedGroupName = computed(() => {
  const group = groupsById.value.get(String(props.selectedGroup));
  return group ? folderPath(group) : '';
});

function treeRows(includeCollapsed = false) {
  const rows = [];
  function collect(parentId, depth) {
    for (const group of childrenByParent.value.get(parentId) || []) {
      const key = String(group.id);
      rows.push({ ...group, depth, hasChildren: childrenByParent.value.has(key) });
      if (includeCollapsed || expandedIds.value.has(key)) collect(key, depth + 1);
    }
  }
  collect(null, 0);
  return rows;
}

const filteredGroups = computed(() => {
  const query = searchQuery.value.trim().toLowerCase();
  if (!query) return treeRows();
  return groups.value.filter((group) => folderPath(group).toLowerCase().includes(query));
});

const recentGroups = computed(() => {
  if (!props.selectedCompany) return [];

  const recentIds = recentGroupsByCompany.value[props.selectedCompany] || [];
  const groupMap = new Map(groups.value.map((group) => [String(group.id), group]));

  return recentIds.map((id) => groupMap.get(String(id))).filter(Boolean);
});

function loadRecentGroups() {
  try {
    return JSON.parse(localStorage.getItem(RECENT_STORAGE_PREFIX) || '{}');
  } catch {
    return {};
  }
}

function saveRecentGroups(nextRecentGroups) {
  recentGroupsByCompany.value = nextRecentGroups;
  localStorage.setItem(RECENT_STORAGE_PREFIX, JSON.stringify(nextRecentGroups));
}

function rememberGroup(groupId) {
  if (!props.selectedCompany || !groupId) return;

  const current = recentGroupsByCompany.value[props.selectedCompany] || [];
  const normalizedGroupId = String(groupId);
  const nextForCompany = [
    normalizedGroupId,
    ...current.filter((id) => String(id) !== normalizedGroupId),
  ].slice(0, RECENT_LIMIT);

  saveRecentGroups({
    ...recentGroupsByCompany.value,
    [props.selectedCompany]: nextForCompany,
  });
}

function selectCompany(company) {
  emit('update:selectedCompany', company.value);
  emit('company-change', company.value);
}

function selectGroup(group) {
  for (const parent of ancestors(group)) expandedIds.value.add(String(parent.id));
  emit('update:selectedGroup', group.id);
  rememberGroup(group.id);
}

function selectFileSearchGroup(group) {
  const folder = groupsById.value.get(String(group.groupId));
  if (!folder) return;
  selectGroup(folder);
  emit('file-search-group-selected', {
    groupId: group.groupId,
    query: searchQuery.value.trim(),
  });
}

function updateSearchQuery(value) {
  searchQuery.value = value;
  emit('search-change', value);
}

function handleSearchInput(event) {
  updateSearchQuery(event.target.value);
}

async function createGroup() {
  const name = newGroupName.value.trim();
  if (!props.selectedCompany || isCreating.value) return;
  if (!name) {
    toast.warning('폴더 이름을 입력하세요.');
    return;
  }

  isCreating.value = true;
  try {
    const res = await authFetch(`${groupUrl}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name, company: props.selectedCompany }),
    });

    if (res.ok) {
      newGroupName.value = '';
      emit('group-created');
      toast.success('그룹이 생성되었습니다.');
    } else if (res.status === 409) {
      toast.error('이미 존재하는 그룹 이름입니다.');
    } else {
      toast.error('그룹 생성 실패');
    }
  } catch (error) {
    console.error(error);
    toast.error('그룹 생성 중 오류 발생');
  } finally {
    isCreating.value = false;
  }
}

function handleGroupDeleted(groupId) {
  const deletedGroupId = String(groupId);
  const nextRecentGroups = {
    ...recentGroupsByCompany.value,
    [props.selectedCompany]: (recentGroupsByCompany.value[props.selectedCompany] || []).filter(
      (id) => String(id) !== deletedGroupId,
    ),
  };

  saveRecentGroups(nextRecentGroups);
  emit('group-deleted', groupId);
}

function isSameGroup(left, right) {
  return String(left) === String(right);
}

function hasUnreadChanges(groupId) {
  return Boolean(props.groupHasUnreadChangesById[groupId]);
}

function startResize() {
  isResizing = true;
  document.addEventListener('mousemove', handleMouseMove);
  document.addEventListener('mouseup', stopResize);
  document.body.style.cursor = 'col-resize';
  document.body.style.userSelect = 'none';
}

function handleMouseMove(event) {
  if (!isResizing || !sidebarRef.value) return;

  const rect = sidebarRef.value.getBoundingClientRect();
  const nextWidth = event.clientX - rect.left;
  sidebarWidth.value = Math.max(240, Math.min(nextWidth, 520));
}

function stopResize() {
  isResizing = false;
  document.removeEventListener('mousemove', handleMouseMove);
  document.removeEventListener('mouseup', stopResize);
  document.body.style.cursor = '';
  document.body.style.userSelect = '';
}

onUnmounted(() => {
  if (isResizing) stopResize();
});

watch(
  () => props.selectedCompany,
  () => {
    updateSearchQuery('');
    newGroupName.value = '';
    expandedIds.value.clear();
    folderAction.value = null;
    endFolderDrag();
  },
);
</script>

<template>
  <aside
    ref="sidebarRef"
    class="relative flex h-full shrink-0 flex-col border-r border-gray-200 bg-white shadow-sm"
    :style="{ width: `${sidebarWidth}px` }"
  >
    <div class="border-b border-gray-200 p-4">
      <h2 class="mb-3 text-lg font-bold text-gray-800">업무파일</h2>
      <div class="grid grid-cols-2 gap-1 rounded-lg bg-gray-100 p-1">
        <button
          v-for="company in companyEntries"
          :key="company.value"
          type="button"
          class="rounded-md px-2 py-1.5 text-sm font-semibold transition-colors"
          :class="
            selectedCompany === company.value
              ? 'bg-white text-blue-700 shadow-sm'
              : 'text-gray-500 hover:bg-white/70 hover:text-gray-800'
          "
          @click="selectCompany(company)"
        >
          {{ company.name.replace('운수', '').replace('여객', '').replace('전기', '') }}
        </button>
      </div>
    </div>

    <div class="flex min-h-0 flex-1 flex-col">
      <div class="border-b border-gray-100 p-4">
        <div class="relative">
          <Search class="absolute top-2.5 left-2.5 h-4 w-4 text-gray-400" />
          <input
            :value="searchQuery"
            type="text"
            :disabled="!selectedCompany"
            placeholder="폴더/파일 검색..."
            class="w-full rounded-md border border-gray-200 bg-gray-50 py-2 pr-8 pl-8 text-sm text-gray-800 transition focus:border-blue-500 focus:bg-white focus:outline-none focus:ring-1 focus:ring-blue-500 disabled:cursor-not-allowed disabled:bg-gray-100 disabled:text-gray-400"
            @input="handleSearchInput"
            @compositionupdate="handleSearchInput"
            @compositionend="handleSearchInput"
          />
          <button
            v-if="searchQuery"
            type="button"
            class="absolute top-2 right-2 rounded p-0.5 text-gray-400 hover:bg-gray-100 hover:text-gray-600"
            title="검색어 지우기"
            @click="updateSearchQuery('')"
          >
            <X class="h-4 w-4" />
          </button>
        </div>

        <div class="mt-3 flex gap-2">
          <input
            v-model="newGroupName"
            type="text"
            :disabled="!selectedCompany"
            placeholder="새 폴더 이름"
            class="min-w-0 flex-1 rounded-md border border-gray-200 px-3 py-2 text-sm focus:border-blue-500 focus:outline-none focus:ring-1 focus:ring-blue-500 disabled:cursor-not-allowed disabled:bg-gray-100"
            @keyup.enter="createGroup"
          />
          <button
            type="button"
            :disabled="!selectedCompany || !newGroupName.trim() || isCreating"
            class="flex h-9 w-9 shrink-0 items-center justify-center rounded-md bg-blue-600 text-white transition hover:bg-blue-700 disabled:cursor-not-allowed disabled:bg-gray-300"
            title="최상위 폴더 추가"
            @click="createGroup"
          >
            <Plus class="h-4 w-4" />
          </button>
        </div>
      </div>

      <div v-if="!selectedCompany" class="flex flex-1 items-center justify-center px-6 text-center text-sm text-gray-400">
        회사를 선택하면 폴더 목록이 표시됩니다.
      </div>

      <div v-else class="min-h-0 flex-1 overflow-y-auto p-3">
        <section v-if="recentGroups.length && !searchQuery" class="mb-5">
          <h3 class="mb-2 px-2 text-xs font-bold tracking-wider text-gray-400 uppercase">최근 사용</h3>
          <button
            v-for="group in recentGroups"
            :key="`recent-${group.id}`"
            type="button"
            class="flex w-full items-center gap-2 rounded-md px-3 py-2 text-left text-sm transition-colors"
            :class="
              isSameGroup(selectedGroup, group.id)
                ? 'bg-blue-50 font-semibold text-blue-700'
                : 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'
            "
            @click="selectGroup(group)"
          >
            <Folder class="h-4 w-4 shrink-0" :class="isSameGroup(selectedGroup, group.id) ? 'text-blue-500' : 'text-gray-400'" />
            <span class="truncate">{{ folderPath(group) }}</span>
            <span
              v-if="hasUnreadChanges(group.id)"
              class="h-2 w-2 shrink-0 rounded-full bg-blue-500"
              title="확인하지 않은 파일 변경이 있습니다"
            ></span>
          </button>
        </section>

        <section v-if="searchQuery.trim().length >= 2" class="mb-5">
          <div class="mb-2 flex items-center justify-between px-2">
            <h3 class="text-xs font-bold tracking-wider text-gray-400 uppercase">파일이 있는 폴더</h3>
            <span class="text-xs text-gray-400">{{ fileSearchGroups.length }}</span>
          </div>

          <div v-if="isFileSearchLoading" class="rounded-md border border-dashed border-blue-100 bg-blue-50/50 py-4 text-center text-sm text-blue-500">
            파일 검색 중...
          </div>

          <div v-else-if="fileSearchGroups.length === 0" class="rounded-md border border-dashed border-gray-200 py-4 text-center text-sm text-gray-400">
            일치하는 파일이 없습니다.
          </div>

          <div v-else class="space-y-0.5">
            <button
              v-for="group in fileSearchGroups"
              :key="`file-${group.groupId}`"
              type="button"
              class="flex w-full min-w-0 items-start gap-2 rounded-md px-3 py-2 text-left text-sm transition-colors"
              :class="
                isSameGroup(selectedGroup, group.groupId)
                  ? 'bg-blue-50 text-blue-700'
                  : 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'
              "
              @click="selectFileSearchGroup(group)"
            >
              <FileText class="mt-0.5 h-4 w-4 shrink-0" :class="isSameGroup(selectedGroup, group.groupId) ? 'text-blue-500' : 'text-gray-400'" />
              <span class="min-w-0 flex-1">
                <span class="block truncate font-semibold">
                  {{ groupsById.has(String(group.groupId)) ? folderPath(groupsById.get(String(group.groupId))) : group.groupName }}
                </span>
                <span class="block truncate text-xs text-gray-400">
                  {{ group.fileNames.join(', ') }}{{ group.matchCount > group.fileNames.length ? ` 외 ${group.matchCount - group.fileNames.length}건` : '' }}
                </span>
              </span>
              <span
                v-if="hasUnreadChanges(group.groupId)"
                class="mt-1 h-2 w-2 shrink-0 rounded-full bg-blue-500"
                title="확인하지 않은 파일 변경이 있습니다"
              ></span>
            </button>
          </div>
        </section>

        <section>
          <div class="mb-2 flex items-center justify-between px-2">
            <h3 class="text-xs font-bold tracking-wider text-gray-400 uppercase">
              {{ searchQuery ? '폴더 검색 결과' : '전체 폴더' }}
            </h3>
            <span class="text-xs text-gray-400">{{ filteredGroups.length }}</span>
          </div>

          <div
            v-if="draggedFolder?.can_move_to_root && draggedFolder.has_parent"
            class="rounded border border-dashed px-3 py-2 text-sm"
            :class="{ 'bg-blue-100': highlightedDestination === '' }"
            @dragover="handleFolderDragOver($event, null)"
            @dragleave="highlightedDestination = null"
            @drop="handleFolderDrop($event, null)"
          >
            회사 최상위
          </div>
          <div v-if="filteredGroups.length === 0" class="py-8 text-center text-sm text-gray-400">
            폴더가 없습니다.
          </div>

          <div v-else class="space-y-0.5">
            <div
              v-for="group in filteredGroups"
              :key="group.id"
              class="group flex items-center rounded-md transition-colors"
              :style="{ paddingInlineStart: `${Math.min(group.depth || 0, 6) * 10}px` }"
              :class="[
                isSameGroup(selectedGroup, group.id) ? 'bg-blue-50' : 'hover:bg-gray-100',
                { 'ring-2 ring-inset ring-blue-500': highlightedDestination === String(group.id) },
              ]"
              @dragover="handleFolderDragOver($event, group)"
              @dragleave="!$event.currentTarget.contains($event.relatedTarget) && (highlightedDestination = null)"
              @drop="handleFolderDrop($event, group)"
            >
              <button
                v-if="group.hasChildren"
                type="button"
                class="ml-1 shrink-0 rounded p-1 hover:bg-gray-200"
                :aria-expanded="expandedIds.has(String(group.id))"
                :aria-label="`${group.name} 하위 폴더 펼치기 또는 접기`"
                @click="toggleFolder(group.id)"
              >
                <ChevronRight
                  class="h-4 w-4"
                  :class="{ 'rotate-90': expandedIds.has(String(group.id)) }"
                />
              </button>
              <button
                type="button"
                class="flex min-w-0 flex-1 items-center gap-2 px-2 py-2 text-left text-sm"
                :title="folderPath(group)"
                :class="isSameGroup(selectedGroup, group.id) ? 'font-semibold text-blue-700' : 'text-gray-600'"
                @click="selectGroup(group)"
                :draggable="Boolean(group.can_manage)"
                @dragstart="group.can_manage && startFolderDrag($event, group)"
                @dragend="endFolderDrag"
              >
                <Folder
                  class="h-4 w-4 shrink-0"
                  :class="isSameGroup(selectedGroup, group.id) ? 'text-blue-500' : 'text-gray-400'"
                />
                <span class="truncate">{{ searchQuery ? folderPath(group) : group.name }}</span>
                <span
                  v-if="hasUnreadChanges(group.id)"
                  class="h-2 w-2 shrink-0 rounded-full bg-blue-500"
                  title="확인하지 않은 파일 변경이 있습니다"
                ></span>
              </button>

              <button
                type="button"
                class="mr-1 shrink-0 rounded p-1 text-gray-500 hover:bg-gray-200 focus-visible:bg-gray-200"
                :aria-label="`${group.name} 더보기`"
                :popovertarget="`folder-menu-${group.id}`"
              >
                <Ellipsis class="size-4" aria-hidden="true" />
              </button>

              <UserAuth :groupId="group.id" :groupName="group.name" :company="selectedCompany" v-slot="{ open: openPermissions }">
                <GroupDelete :groupId="group.id" :groupName="group.name" :company="selectedCompany" @group-deleted="handleGroupDeleted" v-slot="{ open: openDelete }">
                  <div
                    :id="`folder-menu-${group.id}`"
                    popover
                    class="folder-menu w-44 rounded-md border border-gray-200 bg-white p-1 text-sm text-gray-700 shadow-lg"
                  >
                    <button v-if="group.can_create_child" type="button" :popovertarget="`folder-menu-${group.id}`" popovertargetaction="hide" @click="openFolderAction('child', group)">
                      <FolderPlus aria-hidden="true" /> 하위 폴더 추가
                    </button>
                    <button v-if="group.can_manage" type="button" :popovertarget="`folder-menu-${group.id}`" popovertargetaction="hide" @click="openFolderAction('rename', group)">
                      <Pencil aria-hidden="true" /> 이름 변경
                    </button>
                    <button v-if="group.can_manage" type="button" :popovertarget="`folder-menu-${group.id}`" popovertargetaction="hide" @click="openFolderAction('move', group, group.parent_id == null && group.has_parent ? undefined : String(group.parent_id ?? ''))">
                      <FolderInput aria-hidden="true" /> 이동
                    </button>
                    <button type="button" :popovertarget="`folder-menu-${group.id}`" popovertargetaction="hide" @click="openPermissions">
                      <UserPlus aria-hidden="true" /> 권한 수정
                    </button>
                    <button type="button" class="text-red-700" :popovertarget="`folder-menu-${group.id}`" popovertargetaction="hide" @click="openDelete">
                      <Trash2 aria-hidden="true" /> 삭제
                    </button>
                  </div>
                </GroupDelete>
              </UserAuth>
            </div>
          </div>
        </section>
      </div>

      <div v-if="selectedGroupName" class="border-t border-gray-100 px-4 py-3">
        <p class="text-xs text-gray-400">선택된 폴더</p>
        <p class="truncate text-sm font-semibold text-gray-800">{{ selectedGroupName }}</p>
      </div>
    </div>

    <form
      v-if="folderAction"
      class="border-t border-gray-200 p-3"
      @submit.prevent="saveFolderAction"
      @keydown.esc.prevent="!folderActionBusy && (folderAction = null)"
    >
      <label class="block text-sm font-semibold" for="folder-action-value">
        {{ { child: '하위 폴더 이름', rename: '새 폴더 이름', move: '이동할 위치' }[folderAction.kind] }}
      </label>
      <p class="truncate text-xs text-gray-500">{{ folderPath(folderAction.group) }}</p>
      <select
        v-if="folderAction.kind === 'move'"
        id="folder-action-value"
        v-model="folderActionValue"
        class="my-2 w-full rounded border p-1 text-sm"
        :disabled="folderActionBusy"
      >
        <option :value="undefined" disabled>이동할 위치를 선택하세요</option>
        <option value="" :disabled="!folderAction.group.can_move_to_root">회사 최상위</option>
        <option v-for="target in moveTargets" :key="target.id" :value="String(target.id)">
          {{ '　'.repeat(target.depth) }}{{ target.name }}
        </option>
      </select>
      <input v-else id="folder-action-value" v-model="folderActionValue" class="my-2 w-full rounded border p-1 text-sm" :disabled="folderActionBusy" />
      <p v-if="movePath" class="truncate text-xs text-gray-500">{{ movePath }}</p>
      <p v-if="folderActionError" role="alert" class="text-xs text-red-700">{{ folderActionError }}</p>
      <div class="flex justify-end gap-2 text-sm">
        <button type="button" :disabled="folderActionBusy" @click="folderAction = null">취소</button>
        <button type="submit" class="rounded bg-blue-700 px-3 py-1 text-white" :disabled="folderActionBusy">
          {{ folderAction.kind === 'move' ? '이동' : '저장' }}
        </button>
      </div>
    </form>

    <div
      class="absolute top-0 right-0 bottom-0 z-20 w-1.5 cursor-col-resize transition-colors hover:bg-blue-400 active:bg-blue-500"
      title="사이드바 크기 조절"
      @mousedown.stop.prevent="startResize"
    ></div>
  </aside>
</template>

<style scoped>
.folder-menu {
  inset: auto;
  margin: 0;
  position-area: block-end span-inline-start;
  position-try-fallbacks: flip-block, flip-inline;
}

.folder-menu button {
  display: flex;
  width: 100%;
  align-items: center;
  gap: 0.5rem;
  border-radius: 0.25rem;
  padding: 0.375rem 0.5rem;
}

.folder-menu button:is(:hover, :focus-visible) {
  background: var(--color-gray-100);
}

.folder-menu svg {
  width: 1rem;
  height: 1rem;
  flex-shrink: 0;
}
</style>
