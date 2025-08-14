<template>
  <div class="dashboard container">
    <div class="dashboard-table">
      <div class="table-header">
        <div class="indicator-column">Показатель</div>
        <div 
          class="data-column header-clickable" 
          :class="{ 'selected-period': selectedPeriod === 'today' }"
          @click="selectPeriod('today')"
        >
          Текущий день
        </div>
        <div 
          class="data-column header-clickable" 
          :class="{ 'selected-period': selectedPeriod === 'yesterday' }"
          @click="selectPeriod('yesterday')"
        >
          Вчера
        </div>
        <div 
          class="data-column header-clickable" 
          :class="{ 'selected-period': selectedPeriod === 'weekDay' }"
          @click="selectPeriod('weekDay')"
        >
          Этот день недели
        </div>
      </div>

      <div class="chart-container">
        <h3 class="chart-title">{{ getChartTitle() }}</h3>
        <canvas ref="chartCanvas" id="period-chart"></canvas>
      </div>
      
      <div 
        v-for="(row, index) in tableData" 
        :key="index"
        class="table-row"
        :class="{ 'selected-row': selectedRowIndex === index }"
        @click="selectRow(index)"
      >
        <div class="indicator-column">{{ row.indicator }}</div>
        <div class="data-column" v-if="selectedPeriod">
          {{ formatNumber(getCurrentValue(row)) }}
        </div>
        <div class="data-column" v-if="selectedPeriod">
          {{ formatNumber(getComparisonValue(row)) }}
        </div>
        <div class="data-column" v-if="selectedPeriod" :class="getChangeClass(row.change)">
          <span class="change-percent">{{ row.change > 0 ? '+' : '' }}{{ row.change }}%</span>
        </div>
        <template v-if="!selectedPeriod">
          <div class="data-column">{{ formatNumber(row.today) }}</div>
          <div class="data-column" :class="getChangeClass(row.change)">
            {{ formatNumber(row.yesterday) }}
            <span class="change-percent" v-if="row.change !== 0">{{ row.change > 0 ? '+' : '' }}{{ row.change }}%</span>
          </div>
          <div class="data-column">{{ formatNumber(row.weekDay) }}</div>
        </template>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, watch } from 'vue'
import { Chart, registerables } from 'chart.js'

Chart.register(...registerables)

const selectedPeriod = ref(null)
const selectedRowIndex = ref(0)
const chartCanvas = ref(null)
let chartInstance = null

const tableData = ref([
  {
    indicator: 'Выручка, руб',
    today: 500521,
    yesterday: 480521,
    change: 4,
    weekDay: 4805121,
    chartData: {
      today: [0, 250000, 350000, 480000, 420000, 380000, 500521],
      yesterday: [0, 240000, 330000, 460000, 400000, 360000, 480521],
      weekDay: [4200000, 4500000, 4300000, 4800000, 4600000, 4900000, 4805121]
    }
  },
  {
    indicator: 'Наличные',
    today: 300000,
    yesterday: 300000,
    change: 0,
    weekDay: 300000,
    chartData: {
      today: [280000, 290000, 295000, 300000, 305000, 300000, 300000],
      yesterday: [275000, 285000, 290000, 295000, 300000, 295000, 300000],
      weekDay: [2800000, 2900000, 2950000, 3000000, 3050000, 3000000, 300000]
    }
  },
  {
    indicator: 'Безналичный расчет',
    today: 100000,
    yesterday: 100000,
    change: 0,
    weekDay: 100000,
    chartData: {
      today: [95000, 98000, 99000, 100000, 101000, 100000, 100000],
      yesterday: [94000, 97000, 98000, 99000, 100000, 99000, 100000],
      weekDay: [950000, 980000, 990000, 1000000, 1010000, 1000000, 100000]
    }
  },
  {
    indicator: 'Кредитные карты',
    today: 100521,
    yesterday: 100521,
    change: 0,
    weekDay: 100521,
    chartData: {
      today: [98000, 99000, 100000, 100521, 101000, 100521, 100521],
      yesterday: [97500, 98500, 99500, 100000, 100521, 100000, 100521],
      weekDay: [980000, 990000, 1000000, 1005210, 1010000, 1005210, 100521]
    }
  },
  {
    indicator: 'Средний чек, руб',
    today: 1300,
    yesterday: 900,
    change: 44,
    weekDay: 900,
    chartData: {
      today: [800, 850, 900, 950, 1000, 1200, 1300],
      yesterday: [750, 800, 850, 880, 900, 880, 900],
      weekDay: [850, 900, 920, 880, 950, 920, 900]
    }
  },
  {
    indicator: 'Средний гость, руб',
    today: 1200,
    yesterday: 800,
    change: 50,
    weekDay: 800,
    chartData: {
      today: [700, 750, 800, 850, 900, 1100, 1200],
      yesterday: [650, 700, 750, 780, 800, 780, 800],
      weekDay: [750, 800, 820, 780, 850, 820, 800]
    }
  },
  {
    indicator: 'Удаления из чека (после оплаты), руб',
    today: 1000,
    yesterday: 1100,
    change: -9,
    weekDay: 900,
    chartData: {
      today: [1200, 1150, 1100, 1050, 1000, 1100, 1000],
      yesterday: [1250, 1200, 1150, 1100, 1100, 1150, 1100],
      weekDay: [1150, 1100, 1080, 1120, 1050, 1080, 900]
    }
  },
  {
    indicator: 'Удаления из чека (до оплаты), руб',
    today: 1300,
    yesterday: 1300,
    change: 0,
    weekDay: 900,
    chartData: {
      today: [1250, 1280, 1300, 1320, 1300, 1300, 1300],
      yesterday: [1200, 1250, 1280, 1300, 1300, 1280, 1300],
      weekDay: [1280, 1300, 1290, 1310, 1300, 1290, 900]
    }
  },
  {
    indicator: 'Количество чеков',
    today: 34,
    yesterday: 36,
    change: -6,
    weekDay: 34,
    chartData: {
      today: [30, 32, 36, 35, 33, 36, 34],
      yesterday: [32, 34, 38, 37, 35, 38, 36],
      weekDay: [32, 36, 34, 38, 33, 34, 34]
    }
  },
  {
    indicator: 'Количество гостей',
    today: 34,
    yesterday: 36,
    change: -6,
    weekDay: 32,
    chartData: {
      today: [28, 30, 36, 33, 31, 36, 34],
      yesterday: [30, 32, 38, 35, 33, 38, 36],
      weekDay: [30, 36, 32, 36, 31, 32, 32]
    }
  }
])

const selectPeriod = (period) => {
  selectedPeriod.value = selectedPeriod.value === period ? null : period
  if (selectedRowIndex.value !== null) {
    selectRow(selectedRowIndex.value)
  }
}

const selectRow = async (index) => {
  if (chartInstance) {
    chartInstance.destroy()
    chartInstance = null
  }
  
  selectedRowIndex.value = index
  
  if (selectedRowIndex.value !== null) {
    await nextTick()
    createChart()
  }
}

const createChart = () => {
  const canvas = chartCanvas.value
  if (!canvas || selectedRowIndex.value === null) return
  
  const ctx = canvas.getContext('2d')
  const selectedRow = tableData.value[selectedRowIndex.value]
  
  let chartData, labels, title
  
  if (selectedPeriod.value) {
    chartData = selectedRow.chartData[selectedPeriod.value]
    if (selectedPeriod.value === 'weekDay') {
      labels = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
      title = `${selectedRow.indicator} - за этот день недели`
    } else {
      labels = ['6 дней назад', '5 дней назад', '4 дня назад', '3 дня назад', '2 дня назад', 'Вчера', selectedPeriod.value === 'today' ? 'Сегодня' : 'Вчера']
      title = `${selectedRow.indicator} - ${selectedPeriod.value === 'today' ? 'за текущий день' : 'за вчера'}`
    }
  } else {
    chartData = selectedRow.chartData.today
    labels = ['6 дней назад', '5 дней назад', '4 дня назад', '3 дня назад', '2 дня назад', 'Вчера', 'Сегодня']
    title = `${selectedRow.indicator} - за текущий день`
  }
  
  chartInstance = new Chart(ctx, {
    type: 'line',
    data: {
      labels: labels,
      datasets: [{
        label: selectedRow.indicator,
        data: chartData,
        borderColor: '#4a9b8e',
        backgroundColor: 'transparent',
        borderWidth: 3,
        pointBackgroundColor: '#4a9b8e',
        pointBorderColor: '#4a9b8e',
        pointRadius: 4,
        pointHoverRadius: 6,
        tension: 0.1
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: {
          display: false
        }
      },
      scales: {
        x: {
          grid: {
            display: false
          },
          ticks: {
            color: '#666',
            font: {
              size: 12
            }
          }
        },
        y: {
          grid: {
            color: '#e0e0e0',
            lineWidth: 1
          },
          ticks: {
            color: '#666',
            font: {
              size: 12
            },
            callback: function(value) {
              return formatNumber(value)
            }
          }
        }
      },
      interaction: {
        intersect: false,
        mode: 'index'
      }
    }
  })
}

const getChartTitle = () => {
  if (selectedRowIndex.value === null) return ''
  
  const selectedRow = tableData.value[selectedRowIndex.value]
  
  if (selectedPeriod.value) {
    const titles = {
      today: 'за текущий день',
      yesterday: 'за вчера',
      weekDay: 'за этот день недели'
    }
    return `${selectedRow.indicator} - ${titles[selectedPeriod.value]}`
  }
  
  return `${selectedRow.indicator} - за текущий день`
}

const formatNumber = (num) => {
  if (typeof num !== 'number') return num
  return num.toLocaleString('ru-RU')
}

const getChangeClass = (change) => {
  if (change > 0) return 'positive-change'
  if (change < 0) return 'negative-change'
  return 'neutral-change'
}

const getCurrentValue = (row) => {
  if (!selectedPeriod.value) return row.today
  return row[selectedPeriod.value]
}

const getComparisonValue = (row) => {
  switch (selectedPeriod.value) {
    case 'today':
      return row.yesterday
    case 'yesterday':
      return row.today
    case 'weekDay':
      return row.today
    default:
      return row.yesterday
  }
}

onMounted(async () => {
  selectedRowIndex.value = 0       
  await nextTick()                  
  createChart()                  
})
</script>

<style lang="scss" scoped>

.container {
  width: 1200px;
  margin: 0 auto;
}
.dashboard {
  padding: 20px;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.dashboard-table {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.table-header {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  background-color: #f1f3f4;
  padding: 16px;
  font-weight: 600;
  color: #5f6368;
  font-size: 14px;
  border-bottom: 1px solid #e8eaed;
}

.header-clickable {
  cursor: pointer;
  transition: all 0.2s ease;
  border-radius: 4px;
  padding: 8px 12px;

  &:hover {
    background-color: #e8eaed;
    color: #3c4043;
  }

  &.selected-period {
    background-color: #4a9b8e;
    color: white;
    font-weight: 700;
  }
}

.table-row {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  padding: 16px;
  border-bottom: 1px solid #e8eaed;
  transition: all 0.2s ease;
  cursor: pointer;

  &:hover {
    background-color: #f8f9fa;
  }

  &.selected-row {
    background-color: #e8f5e8;
    border-left: 4px solid #4a9b8e;
  }

  &:last-child {
    border-bottom: none;
  }
}

.indicator-column {
  color: #3c4043;
  font-weight: 500;
  font-size: 14px;
}

.data-column {
  color: #3c4043;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;

  &.positive-change {
    background-color: #e8f5e8;
    border-radius: 4px;
    padding: 4px 8px;
  }

  &.negative-change {
    background-color: #fce8e6;
    border-radius: 4px;
    padding: 4px 8px;
  }

  &.neutral-change {
    background-color: #f8f9fa;
    border-radius: 4px;
    padding: 4px 8px;
  }
}

.change-percent {
  font-size: 12px;
  font-weight: 600;
  
  .positive-change & {
    color: #137333;
  }
  
  .negative-change & {
    color: #d93025;
  }
  
  .neutral-change & {
    color: #5f6368;
  }
}

.chart-container {
  margin: 20px;
  padding: 20px;
  background-color: #fafbfc;
  border-radius: 8px;
  height: 400px;
  position: relative;
  border-top: 1px solid #e8eaed;
  
  canvas {
    width: 100% !important;
    height: calc(100% - 40px) !important;
  }
}

.chart-title {
  margin: 0 0 16px 0;
  font-size: 16px;
  font-weight: 600;
  color: #3c4043;
  text-align: center;
}

@media (max-width: 768px) {
  .table-header,
  .table-row {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  
  .data-column {
    justify-content: space-between;
    
    &::before {
      content: attr(data-label);
      font-weight: 600;
      color: #5f6368;
    }
  }
  
  .chart-container {
    height: 300px;
    margin: 10px;
    padding: 15px;
  }
}
</style>
