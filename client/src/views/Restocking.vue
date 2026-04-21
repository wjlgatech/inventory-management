<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
        </div>

        <div class="budget-slider-row">
          <input
            type="range"
            min="0"
            max="500000"
            step="1000"
            v-model.number="budget"
            class="budget-slider"
          />
        </div>

        <div class="budget-summary">
          Budget: {{ formatCurrency(budget) }}
          &nbsp;|&nbsp;
          Recommended spend: {{ formatCurrency(recommendedSpend) }}
          &nbsp;|&nbsp;
          Remaining: {{ formatCurrency(budgetRemaining) }}
        </div>

        <div class="place-order-row">
          <button
            class="btn-primary"
            :disabled="placing || recommendations.length === 0"
            @click="placeOrder"
          >
            {{ placing ? 'Placing...' : t('restocking.placeOrder') }}
          </button>
        </div>

        <div v-if="orderSuccess" class="banner banner-success">
          {{ t('restocking.orderPlaced') }}
        </div>
        <div v-if="orderError" class="banner banner-error">
          {{ t('restocking.orderError') }}
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.quantity') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.totalCost') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.forecastedDemand }}</td>
                <td><strong>{{ item.quantity }}</strong></td>
                <td>{{ formatCurrency(item.unitCost) }}</td>
                <td>{{ formatCurrency(item.fullCost) }}</td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ t(`trends.${item.trend}`) }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const inventoryItems = ref([])
    const budget = ref(50000)
    const placing = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(false)

    const costMap = computed(() => {
      const map = {}
      for (const item of inventoryItems.value) {
        map[item.sku] = item.unit_cost
      }
      return map
    })

    const recommendations = computed(() => {
      const map = costMap.value
      const enriched = []

      for (const forecast of allForecasts.value) {
        const unitCost = map[forecast.item_sku]
        if (unitCost === undefined) continue
        enriched.push({
          sku: forecast.item_sku,
          name: forecast.item_name,
          forecastedDemand: forecast.forecasted_demand,
          unitCost,
          trend: forecast.trend
        })
      }

      enriched.sort((a, b) => b.forecastedDemand - a.forecastedDemand)

      const result = []
      let remaining = budget.value

      for (const item of enriched) {
        if (remaining <= 0) break
        const fullCost = item.forecastedDemand * item.unitCost
        let qty = 0
        if (remaining >= fullCost) {
          qty = item.forecastedDemand
        } else if (remaining >= item.unitCost) {
          qty = Math.floor(remaining / item.unitCost)
        } else {
          break
        }
        const lineCost = qty * item.unitCost
        remaining -= lineCost
        result.push({
          sku: item.sku,
          name: item.name,
          forecastedDemand: item.forecastedDemand,
          quantity: qty,
          unitCost: item.unitCost,
          fullCost: lineCost,
          trend: item.trend
        })
      }

      return result
    })

    const recommendedSpend = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.fullCost, 0)
    )

    const budgetRemaining = computed(() => budget.value - recommendedSpend.value)

    const formatCurrency = (value) => {
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD', minimumFractionDigits: 0, maximumFractionDigits: 0 })
    }

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()

        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({
            warehouse: filters.warehouse,
            category: filters.category
          })
        ])

        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    const placeOrder = async () => {
      if (placing.value || recommendations.value.length === 0) return
      placing.value = true
      orderSuccess.value = false
      orderError.value = false

      const payload = {
        id: 'RST-' + Date.now(),
        items: recommendations.value.map(r => ({
          sku: r.sku,
          name: r.name,
          quantity: r.quantity,
          unit_cost: r.unitCost
        })),
        total_value: recommendedSpend.value,
        status: 'Submitted',
        order_date: new Date().toISOString(),
        expected_delivery: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toISOString(),
        notes: null
      }

      try {
        await api.createRestockingOrder(payload)
        orderSuccess.value = true
      } catch (err) {
        console.error('Failed to place restocking order:', err)
        orderError.value = true
      } finally {
        placing.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      placing,
      orderSuccess,
      orderError,
      recommendations,
      recommendedSpend,
      budgetRemaining,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* page container — inherits main-content padding */
}

.budget-card {
  margin-bottom: 1.25rem;
}

.budget-slider-row {
  margin-bottom: 0.75rem;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-summary {
  font-size: 0.938rem;
  color: #64748b;
  font-weight: 500;
  margin-bottom: 1.25rem;
}

.place-order-row {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 0.75rem;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.banner {
  border-radius: 6px;
  padding: 0.75rem 1rem;
  font-size: 0.938rem;
  font-weight: 500;
  margin-top: 0.75rem;
}

.banner-success {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
}

.banner-error {
  background: #fef2f2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
