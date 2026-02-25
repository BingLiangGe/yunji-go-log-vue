<template>
  <div :style="{ height: bodyHeight }">

    <div class="tableList-area">
      <div class="toolBanner">
        <!-- 用户名:
        <el-input clearable v-model="tableList.searchKeyWords.user_name" placeholder="关键词" class="keyWordsInput" /> -->
        日志时间：
        <div class="timeSelect">
          <el-date-picker @change="handleTime" clearable v-model="dateTime" value-format="YYYY-MM-DD HH:mm:ss"
            type="datetimerange" range-separator="-" start-placeholder="开始时间" end-placeholder="结束时间"
            :disabled-date="disabledDateFn" />
        </div>
        <div v-if="tableList.buttonGroupIsShow">
          <el-button type="primary" @click="fSearch" icon="Search" v-if="tableList.buttonList.select">查询</el-button>
          <el-button type="default" @click="fRefresh" icon="Refresh" v-if="tableList.buttonList.select">重置</el-button>
          <!-- <el-button type="success" @click="fCreateEdit('insert')" icon="Plus"
            v-if="tableList.buttonList.insert">新增</el-button>
          <el-button type="primary" @click="fCreateEdit('update')" icon="Edit"
            v-if="tableList.buttonList.update">修改</el-button>
          <el-button type="danger" @click="fDelete('delete')" icon="Delete"
            v-if="tableList.buttonList.delete">删除</el-button> -->
        </div>
      </div>

      <el-table border :highlight-current-row="true" :style="tableList.style" :height="tableList.style.height"
        :data="tableList.data" ref="tableRef" @row-click="fTableRowClick">
        <!-- <TableHeader1/> -->
        <!--    ↓↓↓↓   业务字段  ↓↓↓↓   -->

        <el-table-column prop="system_cn" label="系统" sortable show-overflow-tooltip />
        <el-table-column prop="operator" label="操作人" sortable show-overflow-tooltip />
        <el-table-column prop="account" label="账号" sortable show-overflow-tooltip />
        <el-table-column prop="belong_to" label="所属单位" sortable show-overflow-tooltip />
        <el-table-column prop="menu" label="菜单" sortable show-overflow-tooltip />
        <el-table-column prop="api_operation" label="接口名称" sortable show-overflow-tooltip />
        <el-table-column prop="request_mapping_uri" label="接口地址" sortable show-overflow-tooltip />
        <el-table-column prop="ip" label="IP" sortable show-overflow-tooltip />
        <el-table-column prop="content" label="操作内容" sortable show-overflow-tooltip >
          <template #default="scope">
            <span v-if="scope.row.request_mapping_uri === '/gateway/container/createScanMsg'">
               {{ scope.row.content + scope.row.log_data.request_data.qrCode }}
            </span>
            <span v-else>
              {{ scope.row.content }}
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="request_time" label="请求总消耗时间" sortable show-overflow-tooltip>
          <template #default="scope">
            {{ scope.row.aspect_time + scope.row.cost_time }}ms
          </template>
        </el-table-column>
        <el-table-column prop="operate_time" label="日志时间" sortable show-overflow-tooltip>
          <template #default="scope">
            {{ parseTime(scope.row.operate_time) }}
          </template>
        </el-table-column>
        <el-table-column prop="operate" label="操作" show-overflow-tooltip align="center">
          <template #default="scope">
            <el-button size="mini" type="text" icon="View" @click="handleInfo(scope.row)"
              v-if="scope.row.operate_type && (scope.row.operate_type == 'INSERT' || scope.row.operate_type == 'UPDATE')">查看</el-button>
          </template>
        </el-table-column>

        <!--     ↑↑↑↑   业务字段  ↑↑↑↑   -->
        <!-- <el-table-column prop="status" label="状态" sortable show-overflow-tooltip :formatter="fFormatter"/> -->
        <!-- <TableHeader2/> -->
      </el-table>
    </div>
    <div class="paging-area">
      <Paging :propPage="tableList" @fPageCallback="fPageCallback" />
    </div>

    <!--    新增、修改组件： 需要两个必传参数：1.属性变量、2.新增或者修改后的回调函数 -->
    <CreateEdit :propCreateEdit="curdCreateEdit" @fCreateEditCallback="fCreateEditCallback" />
    <!--    删除组件 : 需要两个必传参数：1.属性变量、2.删除后的回调函数  -->
    <DeleteDataDialog :propDelete="curdDelete" @fDeleteCallback="fDeleteCallback" />
    <!-- 查看记录详情 -->
    <el-dialog width="600px" title="日志详情" v-model="openDetail" destroy-on-close :close-on-click-modal="false"
      append-to-body>
      <el-table :show-header="false" :data="detailData">
        <el-table-column label="" align="right" prop="key" width="300" show-overflow-tooltip />
        <el-table-column label="" align="center" prop="key" width="20">
          <template #default="scope">:</template>
        </el-table-column>
        <el-table-column label="" prop="value" show-overflow-tooltip />
      </el-table>
      <div class="dialog-footer" style="text-align: right; margin-top: 20px">
        <el-button @click="() => {
          openDetail = false;
          detailData = [];
        }
        ">返回</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import commonFunc from '@/libs/common_func'
import { useRouter } from 'vue-router'
import { reactive, toRefs, ref, nextTick } from 'vue'
import { list } from '@/api/system-log/wsg_log'
import { getDetail } from '@/api/system-log/zng_log'
import { show_button, view_button_list } from '@/api/system-setting/auth'
import DeleteDataDialog from '@/components/common/delete_data_dialog.vue'
import TableHeader1 from '@/components/common/table_header1.vue'
import TableHeader2 from '@/components/common/table_header2.vue'
import CreateEdit from './create_edit.vue'
import Paging from '@/components/common/paging.vue'
import Image from '@/components/common/image.vue'

export default {
  name: "UserIndex",
  components: {
    TableHeader1,
    TableHeader2,
    CreateEdit,
    DeleteDataDialog,
    Paging,
    Image
  },
  setup() {
    var dateTime = ref([])
    var openDetail = ref(false)
    const router = useRouter()
    const stateData = reactive({
      detailData: [],
      bodyHeight: commonFunc.BodyHeight(),
      tableRef: {},
      tableList: {
        // 查询相关的关键词
        searchKeyWords: {
          page: 1,
          limit: 20,
          startTime: '',
          endTime: ''
        },
        total: 0, // 数据总条数
        data: [],
        buttonGroupIsShow: false,
        // 本页面可展示的按钮列表全部先定义
        buttonList: {
          insert: 'insert',
          delete: 'delete',
          update: 'update',
          select: 'select',
        },
        style: {
          width: '100%',
          height: commonFunc.TableHeight(),
        }
      },
      // 新增、修改时，传递给子组件的属性变量，
      curdCreateEdit: {
        isShow: false,
        drawerTitle: '',
        curdFormData: {
          action: '',
          id: 0,
          real_name: '',
          user_name: '',
          pass: '',
          phone: '',
          avatar: '',
          status: 1,
          remark: '',
        }
      },
      // 删除数据时，传递给子组件的属性变量，数据格式如下：
      curdDelete: {
        actionName: '',
        isShow: false,
        ids: '',
        delCounts: 0,
        // ↓↓↓  请求接口后服务端返回的 code 和 msg
        serverResCode: 0,
        serverResMsg: '',
      }
    })
    //选择时间
    const handleTime = (arr) => {
      if (arr && arr.length) {
        stateData.tableList.searchKeyWords.startTime = arr[0]
        stateData.tableList.searchKeyWords.endTime = arr[1]
      } else {
        stateData.tableList.searchKeyWords.startTime = undefined
        stateData.tableList.searchKeyWords.endTime = undefined
      }
    };

    // 日期格式化
    const parseTime = (time, pattern) => {
      if (arguments.length === 0 || !time) {
        return null
      }
      return time.replace('T', ' ').replace('Z', '');
    };


    // 比当前时间大的时间禁用
    const disabledDateFn = (time) => {
      return time.getTime() >= Date.now();
    };
    //重置
    const fRefresh = () => {
      dateTime.value = [];
      stateData.tableList.searchKeyWords.startTime = undefined;
      stateData.tableList.searchKeyWords.endTime = undefined;
      fSearch();
    };
    //格式化数据
    const formatArray = (arr) => {
      return arr.map(item => {
        if (item.value && typeof item.value !== 'string') {
          item.value = JSON.stringify(item.value);
        } else if (item.value === undefined || item.value === null) {
          item.value = '';
        }
        return item;
      });
    };
    //查看记录详情
    const handleInfo = (row) => {
      openDetail.value = true
      nextTick(() => {
        getDetail({ info_id: row.info_id, system: 'HYGIENE' }).then((response) => {
          if (response.data.data && response.data.data.result) {
            stateData.detailData = formatArray(response.data.data.result);
          }
        });
      })
    };
    //界面元素鉴权后显示
    const btnElementAuth = () => {
      view_button_list(router.currentRoute.value.meta.id).then(res => {
        show_button(res.data.data, stateData.tableList.buttonList)
        stateData.tableList.buttonGroupIsShow = true
        fSearch()
      }).catch(res => {
      })
    }
    btnElementAuth()

    // 查询相关======================
    const fSearch = () => {
      list(stateData.tableList.searchKeyWords).then(res => {
        stateData.tableList.data = res.data.data.result
        stateData.tableList.total = res.data.data.count
      }).catch(res => {
        stateData.tableList.data = []
        stateData.tableList.total = 0
      })
    }
    // 分页组件回调函数
    const fPageCallback = () => {
      fSearch()
    }

    // 新增、修改相关
    const fCreateEdit = (action) => {
      switch (action) {
        case 'insert':
          stateData.curdCreateEdit.curdFormData.status = 1
          delete stateData.curdCreateEdit.curdFormData['id']  // 去除新增无关的字段 id
          break;
        case 'update':
          const selectedArray = stateData.tableRef.getSelectionRows()
          if (commonFunc.Curd.EditCheck(selectedArray.length === 1)) {
            stateData.curdCreateEdit.curdFormData = Object.assign({}, selectedArray[0])
            stateData.curdCreateEdit.curdFormData.pass = '####*****####'  // 密码掩码，该掩码表示不对密码做任何操作
            delete stateData.curdCreateEdit.curdFormData['created_at']  // 去除更新无关的字段
            delete stateData.curdCreateEdit.curdFormData['updated_at']
          } else {
            return
          }
          break;
      }
      stateData.curdCreateEdit.curdFormData.action = action
      stateData.curdCreateEdit.drawerTitle = commonFunc.CurdActionName[action]
      stateData.curdCreateEdit.isShow = true
    }
    const fCreateEditCallback = () => {
      fSearch()
    }

    // 删除之前收集请求参数、弹出对话框
    const fDelete = (action) => {
      const selectedArray = stateData.tableRef.getSelectionRows()
      const resObj = commonFunc.GetArrayColumnConcatVals(selectedArray, 'id')
      if (commonFunc.Curd.DestroyCheckForOneItem(resObj.id.length === 1)) {
        stateData.curdDelete.actionName = commonFunc.CurdActionName[action]
        stateData.curdDelete.isShow = true
        stateData.curdDelete.ids = resObj.id.toString()
        stateData.curdDelete.delCounts = resObj.id.length
      }
    }
    //请求接口删除数据
    const fDeleteCallback = () => {
      destroy(stateData.curdDelete.ids).then(res => {
        stateData.curdDelete.serverResCode = res.data.code
        stateData.curdDelete.serverResMsg = res.data.msg
        fSearch()

      }).catch(errResponse => {
        stateData.curdDelete.serverResCode = errResponse.response.status
        stateData.curdDelete.serverResMsg = errResponse.response.data.msg
      })
    }
    // 格式化 status 字段
    const fFormatter = (row, column) => {
      return commonFunc.StatusMap[row.status]
    }
    const fTableRowClick = (row, column, event) => {
      stateData.tableRef.toggleRowSelection(row, undefined)
    }

    // 导出变量、函数
    return {
      ...toRefs(stateData),
      handleTime,
      parseTime,
      dateTime,
      disabledDateFn,
      fRefresh,
      fSearch,
      fPageCallback,
      fCreateEdit,
      fCreateEditCallback,
      fDelete,
      fDeleteCallback,
      fFormatter,
      fTableRowClick,
      handleInfo,
      openDetail,
    }
  }
}
</script>

<style scoped>
.keyWordsInput {
  width: 150px;
  margin-left: 4px;
  margin-right: 10px;
}

.timeSelect {
  width: 400px;
  margin-left: 4px;
  margin-right: 10px;
}
</style>
