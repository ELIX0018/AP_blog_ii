<template>
  <BackgroundPlate title="随笔一记" description="听说休息不规律,对身体危害很大;吓得我天天熬夜,熬得很有规律。" color="#f4511e"></BackgroundPlate>
   <n-grid :cols="6" >
    <n-gi style="min-height: 100vh" :offset="clientWidth>1075?1:0" :span="clientWidth>1075?4:6">
      <n-card v-if="isAdmin" :embedded="isdarkTheme" :bordered="!isdarkTheme" style="margin-bottom: 20px">
        <template #header>
          <n-space justify="space-between" style="width: 100%">
            <n-h4 prefix="bar" class="margin-bottom0px">
              发布随笔
            </n-h4>
            <n-button
              :type="showEditor ? 'info' : 'primary'"
              @click="toggleEditor"
            >
              <template #icon>
                <n-icon :component="showEditor ? RemoveOutline : AddOutline" />
              </template>
              {{ showEditor ? '收起' : '展开' }}
            </n-button>
          </n-space>
        </template>
        <n-collapse-transition>
          <div v-show="showEditor">
            <n-form :label-width="80" label-placement="left">
              <n-form-item label="标题">
                <n-input
                  v-model:value="diaryTitle"
                  placeholder="请输入随笔标题（可选，不填则使用默认标题）"
                  clearable
                />
              </n-form-item>
              <n-form-item label="内容">
                <MdEditor
                  ref="mdeditorRef"
                  :toolbars="editorToolbars"
                  :theme="isdarkTheme ? 'dark' : 'light'"
                  v-model="diaryContent"
                  @onUploadImg="onUploadImg"
                  style="min-height: 300px"
                >
                  <template #defToolbars>
                    <NormalToolbar title="字体颜色" @onClick="showColorPicker = true">
                      <template #trigger>
                        <n-icon style="padding-bottom: 5px;cursor: pointer" :size="20">
                          <ColorPaletteOutline />
                        </n-icon>
                      </template>
                    </NormalToolbar>
                  </template>
                </MdEditor>
              </n-form-item>
            </n-form>
            <n-divider />
            <n-space justify="end">
              <n-button @click="clearContent">
                清空
              </n-button>
              <n-button
                type="primary"
                :loading="publishing"
                @click="publishDiary"
              >
                <template #icon>
                  <n-icon :component="SendOutline" />
                </template>
                发布随笔
              </n-button>
            </n-space>
          </div>
        </n-collapse-transition>
      </n-card>
      <n-card :embedded="isdarkTheme" :bordered="!isdarkTheme">
        <n-timeline size="large">
          <template v-if="loadingCard">
            <n-skeleton v-for="n in 3" :key="n" height="100px" style="margin-bottom: 20px" />
          </template>
          <template v-else>
            <DiaryModule 
              v-for="(diary,index) in diaryList" 
              :key="diary.id" 
              v-motion-pop   
              v-motion-slide-visible-once-bottom   
              :diary="diary"
              :index="index"
            ></DiaryModule>
          </template>
        </n-timeline>
        <n-divider/>
        <n-space justify="center">
          <n-spin v-if="loadingCard" size="medium" />
          <n-text v-else-if="loadingEnd" depth="3">
            <n-icon :size="15">
              <PawOutline></PawOutline>
            </n-icon> 没有更多了
          </n-text>
          <n-text v-else-if="diaryList.length === 0" depth="3">
            <n-icon :size="15">
              <PawOutline></PawOutline>
            </n-icon> 暂无随笔内容
          </n-text>
        </n-space>
      </n-card>
    </n-gi>
  </n-grid>
  <n-modal v-model:show="showColorPicker" :show-icon="false" preset="card" style="width: 240px; padding: 0;">
    <div class="color-picker-container">
      <div class="color-grid">
        <div
          v-for="color in colorOptions"
          :key="color.value"
          class="color-item"
          :style="{ backgroundColor: color.value }"
          @click="applyColor(color.value)"
        >
          <span v-if="color.value === '#ffffff'" class="white-border"></span>
        </div>
      </div>
    </div>
  </n-modal>
</template>

<script setup lang="ts">
import BackgroundPlate from '../components/background/BackgroundPlate.vue'
import DiaryModule from '../components/Diary/DiaryModule.vue';
import {PawOutline, AddOutline, RemoveOutline, SendOutline, ColorPaletteOutline} from '@vicons/ionicons5'
import {VaeStore} from "../store";
import { getDiariesApi, createDiaryApi, uploadArticleImageApi } from '../utils/api'
import {storeToRefs} from "pinia";
import {computed, inject, onActivated, reactive, ref, watch, onMounted} from "vue";
import {useMessage, useDialog} from "naive-ui";
import {onBeforeRouteLeave} from "vue-router";
import { MdEditor, NormalToolbar } from 'md-editor-v3';
import 'md-editor-v3/lib/style.css';
import * as imageConversion from "image-conversion";
import axios from "axios";

const store = VaeStore();
let {clientWidth,distanceToBottom,distanceToTop,isdarkTheme,userInfo} = storeToRefs(store);
const pageData=reactive({page:1,limit:8,apple:'1'});
const message = useMessage()
const dialog = useDialog()

const diaryList = ref<any[]>([]);
const loadingCard = ref(true);
const loadingEnd = ref(false);

const isAdmin = computed(() => {
  return userInfo.value && userInfo.value.userPowerId >= 999;
});

const showEditor = ref(false);
const diaryTitle = ref('');
const diaryContent = ref('');
const publishing = ref(false);
const CompressionSize = ref(200);
const mdeditorRef = ref<any>(null);

const showColorPicker = ref(false);
const colorOptions = [
  { label: '红色', value: '#ef4444' },
  { label: '橙色', value: '#f97316' },
  { label: '黄色', value: '#eab308' },
  { label: '绿色', value: '#22c55e' },
  { label: '青色', value: '#06b6d4' },
  { label: '蓝色', value: '#3b82f6' },
  { label: '紫色', value: '#a855f7' },
  { label: '粉色', value: '#ec4899' },
  { label: '黑色', value: '#1f2937' },
  { label: '灰色', value: '#6b7280' },
  { label: '深灰', value: '#374151' },
  { label: '白色', value: '#ffffff' },
];

const applyColor = (color: string) => {
  showColorPicker.value = false;
  if (mdeditorRef.value) {
    mdeditorRef.value.insert((selectedText: string) => {
      const text = selectedText || '彩色文字';
      return {
        targetValue: `<span style="color: ${color};">${text}</span>`,
        select: true,
        deviationStart: `<span style="color: ${color};">`.length,
        deviationEnd: `</span>`.length
      };
    });
  }
};

const editorToolbars = [
  'bold',
  'underline',
  'italic',
  '-',
  'title',
  'strikeThrough',
  'sub',
  'sup',
  'quote',
  'unorderedList',
  'orderedList',
  'task',
  '-',
  'codeRow',
  'code',
  'link',
  'image',
  'table',
  0,
  '-',
  'revoke',
  'next',
  '=',
  'pageFullscreen',
  'fullscreen',
  'preview',
  'htmlPreview',
];

const toggleEditor = () => {
  showEditor.value = !showEditor.value;
};

const clearContent = () => {
  dialog.warning({
    title: '确认清空',
    content: '确定要清空所有内容吗？此操作不可撤销。',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: () => {
      diaryTitle.value = '';
      diaryContent.value = '';
      message.success('已清空');
    }
  });
};

const publishDiary = async () => {
  if (!diaryContent.value.trim()) {
    message.error('请输入随笔内容');
    return;
  }

  publishing.value = true;
  try {
    let content = diaryContent.value;
    if (diaryTitle.value.trim()) {
      content = `# ${diaryTitle.value}\n\n${content}`;
    }

    const response = await createDiaryApi({
      content: content
    });

    if (response.ec === '0') {
      message.success('随笔发布成功！');
      diaryTitle.value = '';
      diaryContent.value = '';
      showEditor.value = false;
      pageData.page = 1;
      loadingEnd.value = false;
      await get_DiarysAll();
    } else {
      message.error('发布失败: ' + (response.em || '未知错误'));
    }
  } catch (error: any) {
    console.error('发布随笔失败:', error);
    const errorMsg = error?.response?.data?.em || error?.message || '网络错误，发布失败';
    message.error(errorMsg);
  } finally {
    publishing.value = false;
  }
};

const onUploadImg = async (files: FileList, callback: (urls: string[]) => void) => {
  const res = await Promise.all(
    Array.from(files).map((file) => {
      return new Promise((rev, rej) => {
        imageConversion.compressAccurately(file, CompressionSize.value > 0 ? CompressionSize.value : undefined).then(async (compressedFile) => {
          const newFile = new File([compressedFile], file.name, { type: compressedFile.type, lastModified: Date.now() });
          try {
            const formData = new FormData();
            formData.append('image', newFile);
            const uploadRes = await axios.post('/api/upload/article', formData, {
              headers: { 'Content-Type': 'multipart/form-data' }
            });
            if (uploadRes.data.ec === '0') {
              rev(uploadRes.data.data.url);
            } else {
              message.error(uploadRes.data.em || '上传失败');
              rej(uploadRes.data.em);
            }
          } catch (error: any) {
            console.error('上传图片失败:', error);
            message.error('图片上传失败，请稍后重试');
            rej(error);
          }
        });
      });
    })
  );
  callback(res.map((item: any) => item));
};

//获取所有日记
const get_DiarysAll = async () => {
  try {
    loadingCard.value = true;
    const response = await getDiariesApi({
      page: pageData.page,
      limit: pageData.limit
    });
    
    if (response && response.ec === '0') {
      if (pageData.page === 1) {
        diaryList.value = response.data.diaries;
      } else {
        diaryList.value = [...diaryList.value, ...response.data.diaries];
      }
      
      // 检查是否还有更多数据
      if (response.data.diaries.length < pageData.limit) {
        loadingEnd.value = true;
      }
    } else {
      const errorMsg = response ? response.em : '未知错误';
      message.error('获取随笔失败: ' + errorMsg);
    }
  } catch (error: any) {
    console.error('获取随笔失败:', error);
    const errorMsg = error?.response?.data?.em || error?.message || '网络错误，无法获取随笔';
    message.error(errorMsg);
  } finally {
    loadingCard.value = false;
  }
}

// 组件挂载时获取日记
onMounted(() => {
  get_DiarysAll();
});



//监听滚动条
watch(() => distanceToBottom.value, (newValue, oldValue) => {
  //如果滚动到了底部
  if(newValue<60 && !loadingCard.value && !loadingEnd.value){
    pageData.page++;
    get_DiarysAll();
  }
});

//滚动条回到原位
const scrollBy = inject<Function>('scrollBy');
const remeberScroll=ref(0);
// 跳转路由守卫
onBeforeRouteLeave((to, from, next) => {
  // 将当前位置进行一个状态保存
  remeberScroll.value = distanceToTop.value;
  next()
})
//   组件激活
onActivated(() => {
  scrollBy? scrollBy(remeberScroll.value):''
})

</script>

<style scoped>
</style>

<style>
.color-picker-container {
  padding: 12px;
}

.color-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 6px;
}

.color-item {
  aspect-ratio: 1;
  min-width: 24px;
  min-height: 24px;
  border-radius: 4px;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
  position: relative;
}

.color-item:hover {
  transform: scale(1.15);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  z-index: 1;
}

.color-item:active {
  transform: scale(1.1);
}

.white-border {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  pointer-events: none;
}
</style>
