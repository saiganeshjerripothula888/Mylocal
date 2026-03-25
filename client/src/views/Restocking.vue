<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and select items to restock based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else-if="submitted && submittedOrder" class="success-banner">
      <div class="success-inner">
        <div class="success-icon-wrap">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="success-icon">
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" />
            <polyline points="22 4 12 14.01 9 11.01" />
          </svg>
        </div>
        <div class="success-content">
          <h3>Order Placed Successfully</h3>
          <p>Order <strong>{{ submittedOrder.order_number }}</strong> has been created.</p>
          <p>Expected delivery: <strong>{{ submittedOrder.expected_delivery }}</strong></p>
        </div>
      </div>
      <button class="btn-primary" @click="resetOrder">Plan Another Order</button>
    </div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card budget-card">
        <div class="budget-label-row">
          <span class="budget-label">Budget</span>
          <span class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="5000"
          :max="500000"
          :step="5000"
          v-model.number="budget"
        />
        <div class="slider-range-labels">
          <span>{{ currencySymbol }}5,000</span>
          <span>{{ currencySymbol }}500,000</span>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="summary-grid">
        <div class="stat-card info">
          <div class="stat-label">Total Budget</div>
          <div class="stat-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        </div>
        <div :class="['stat-card', isOverBudget ? 'danger' : 'success']">
          <div class="stat-label">Allocated Spend</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div>
        </div>
        <div :class="['stat-card', remainingBudget < 0 ? 'danger' : 'success']">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">{{ currencySymbol }}{{ remainingBudget.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Items Selected</div>
          <div class="stat-value">{{ selectedCount }}</div>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Recommendations</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Demand Gap</th>
                <th>In Stock</th>
                <th>Unit Cost</th>
                <th>Qty</th>
                <th>Line Cost</th>
                <th>Include</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(item, index) in recommendations"
                :key="item.item_sku"
                :class="{ 'row-excluded': orderItems[item.item_sku] && !orderItems[item.item_sku].included }"
              >
                <td class="col-num">{{ index + 1 }}</td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.demand_gap.toLocaleString() }}</td>
                <td>{{ item.quantity_on_hand.toLocaleString() }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td>
                  <input
                    v-if="orderItems[item.item_sku]"
                    type="number"
                    class="qty-input"
                    :value="orderItems[item.item_sku].quantity"
                    :min="0"
                    :disabled="!orderItems[item.item_sku].included"
                    @input="updateQuantity(item.item_sku, $event.target.value)"
                  />
                </td>
                <td>
                  <span v-if="orderItems[item.item_sku] && orderItems[item.item_sku].included && orderItems[item.item_sku].quantity > 0">
                    {{ currencySymbol }}{{ (orderItems[item.item_sku].quantity * item.unit_cost).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
                  </span>
                  <span v-else class="muted">—</span>
                </td>
                <td class="col-include">
                  <input
                    v-if="orderItems[item.item_sku]"
                    type="checkbox"
                    class="include-checkbox"
                    :checked="orderItems[item.item_sku].included"
                    @change="toggleItem(item.item_sku)"
                  />
                </td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="footer-row">
                <td colspan="8" class="footer-label">Totals</td>
                <td class="footer-total">
                  {{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
                </td>
                <td>{{ selectedCount }} items</td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Action Bar -->
      <div class="action-bar">
        <div class="action-left">
          <span v-if="isOverBudget" class="over-budget-warning">Over budget — reduce quantities or deselect items</span>
        </div>
        <button
          class="btn-primary"
          :disabled="selectedCount === 0 || totalCost === 0 || isOverBudget || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Restocking Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const loading = ref(true)
    const error = ref(null)
    const recommendations = ref([])
    const budget = ref(100000)
    const orderItems = ref({})
    const submitting = ref(false)
    const submitted = ref(false)
    const submittedOrder = ref(null)

    const selectedItems = computed(() => {
      return recommendations.value.filter(item => {
        const entry = orderItems.value[item.item_sku]
        return entry && entry.included && entry.quantity > 0
      })
    })

    const totalCost = computed(() => {
      return selectedItems.value.reduce((sum, item) => {
        const entry = orderItems.value[item.item_sku]
        return sum + (entry ? entry.quantity * item.unit_cost : 0)
      }, 0)
    })

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const isOverBudget = computed(() => totalCost.value > budget.value)

    const selectedCount = computed(() => selectedItems.value.length)

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations()
        recommendations.value = data

        const map = {}
        data.forEach(item => {
          map[item.item_sku] = {
            quantity: item.recommended_quantity,
            included: true
          }
        })
        orderItems.value = map
      } catch (err) {
        error.value = 'Failed to load restocking recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const updateQuantity = (sku, value) => {
      const qty = Math.max(0, parseInt(value, 10) || 0)
      if (orderItems.value[sku]) {
        orderItems.value[sku] = { ...orderItems.value[sku], quantity: qty }
      }
    }

    const toggleItem = (sku) => {
      if (orderItems.value[sku]) {
        orderItems.value[sku] = {
          ...orderItems.value[sku],
          included: !orderItems.value[sku].included
        }
      }
    }

    const placeOrder = async () => {
      if (selectedCount.value === 0 || totalCost.value === 0 || isOverBudget.value) return

      submitting.value = true
      try {
        const items = selectedItems.value.map(item => ({
          item_sku: item.item_sku,
          item_name: item.item_name,
          quantity: orderItems.value[item.item_sku].quantity,
          unit_cost: item.unit_cost
        }))

        const result = await api.submitRestockingOrder({
          items,
          total_cost: totalCost.value,
          budget: budget.value
        })

        submittedOrder.value = result
        submitted.value = true
      } catch (err) {
        error.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const resetOrder = () => {
      submitted.value = false
      submittedOrder.value = null
      error.value = null
      loadRecommendations()
    }

    onMounted(loadRecommendations)

    return {
      t,
      currencySymbol,
      loading,
      error,
      recommendations,
      budget,
      orderItems,
      submitting,
      submitted,
      submittedOrder,
      selectedItems,
      totalCost,
      remainingBudget,
      isOverBudget,
      selectedCount,
      updateQuantity,
      toggleItem,
      placeOrder,
      resetOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* Budget Card */
.budget-card {
  margin-bottom: 1.25rem;
  padding: 1.5rem;
}

.budget-label-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 0.875rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.budget-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
  margin-bottom: 0.5rem;
}

.slider-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.25rem;
}

/* Summary Stats Grid */
.summary-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.25rem;
  margin-bottom: 1.25rem;
}

@media (max-width: 900px) {
  .summary-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Table */
.col-num {
  color: #94a3b8;
  width: 32px;
}

.col-include {
  text-align: center;
}

.qty-input {
  width: 80px;
  text-align: center;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  padding: 0.375rem 0.5rem;
  font-size: 0.875rem;
  color: #0f172a;
  background: #f8fafc;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.qty-input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
  background: white;
}

.qty-input:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.include-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.row-excluded {
  opacity: 0.45;
}

.muted {
  color: #94a3b8;
}

/* Footer row */
.footer-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
}

.footer-label {
  font-weight: 600;
  color: #475569;
  font-size: 0.875rem;
  text-align: right;
  padding-right: 0.75rem;
}

.footer-total {
  font-weight: 700;
  color: #0f172a;
  font-size: 0.9375rem;
}

/* Action Bar */
.action-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
  gap: 1rem;
}

.action-left {
  flex: 1;
}

.over-budget-warning {
  font-size: 0.875rem;
  font-weight: 600;
  color: #dc2626;
}

/* Buttons */
.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 8px;
  font-size: 0.9375rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
  white-space: nowrap;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Success Banner */
.success-banner {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: 10px;
  padding: 1.75rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.success-inner {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.success-icon-wrap {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  background: #dcfce7;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.success-icon {
  width: 22px;
  height: 22px;
  color: #16a34a;
}

.success-content h3 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #15803d;
  margin-bottom: 0.375rem;
}

.success-content p {
  font-size: 0.9375rem;
  color: #166534;
  line-height: 1.5;
}

.success-content p + p {
  margin-top: 0.25rem;
}
</style>
