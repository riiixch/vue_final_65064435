<script>
export default {
  name: 'Show_date',
  data() {
    return {
      products: [],
      loading: true
    };
  },
  mounted() {
    this.fetchProducts();
  },
  methods: {
    async fetchProducts() {
      this.loading = true;
      try {
        const response = await fetch('http://localhost/vue_final_id/php_api/product.php');

        if (!response.ok) {
          const errorText = await response.text();
          throw new Error(`HTTP ${response.status}: ${errorText}`);
        }

        const data = await response.json();

        // Check if data is an array
        this.products = Array.isArray(data) ? data : [];
      } catch (error) {
        console.error('Fetch Error Details:', error);
        alert('เกิดข้อผิดพลาดในการโหลดข้อมูลสินค้า: ' + error.message);
      } finally {
        this.loading = false;
      }
    },
    formatCurrency(value) {
      if (!value) return '0.00';
      return new Intl.NumberFormat('th-TH', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      }).format(value);
    }
  }
}
</script>

<template>
  <div class="container py-4">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <div class="d-flex align-items-center gap-2">
        <h2 class="text-primary fw-bold mb-0">รายการสินค้า</h2>
      </div>
      <router-link to="/"
        class="btn btn-primary rounded-pill px-4 shadow-sm btn-hover-effect fw-bold d-flex align-items-center gap-2">
        <span class="fs-5">+</span> เพิ่มสินค้าใหม่
      </router-link>
    </div>

    <div v-if="loading" class="d-flex flex-column align-items-center justify-content-center py-5 my-5">
      <div class="spinner-border text-primary" style="width: 3rem; height: 3rem;" role="status">
        <span class="visually-hidden">กำลังโหลด...</span>
      </div>
      <h5 class="mt-4 text-primary fw-bold">กำลังดึงข้อมูล...</h5>
      <p class="text-muted">โปรดรอสักครู่ ระบบกำลังเชื่อมต่อกับเซิร์ฟเวอร์</p>
    </div>

    <div v-else-if="products.length === 0" class="card shadow-lg border-0 rounded-4 my-4">
      <div class="card-body text-center py-5">
        <div class="display-1 text-muted mb-3">📭</div>
        <h3 class="fw-bold text-dark mb-2">ยังไม่มีข้อมูลสินค้า</h3>
        <p class="text-muted mb-4 fs-5">เริ่มต้นสร้างสินค้าชิ้นแรกของคุณเพื่อนำเสนอในระบบ</p>
        <router-link to="/" class="btn btn-outline-primary rounded-pill px-5 py-2 fw-bold btn-hover-effect">
          ไปหน้าเพิ่มสินค้า
        </router-link>
      </div>
    </div>

    <div v-else class="card border-0 shadow-lg rounded-4 overflow-hidden">
      <div class="table-responsive">
        <table class="table table-hover align-middle mb-0 custom-table">
          <thead class="bg-light">
            <tr>
              <th scope="col" class="text-center py-4" style="width: 80px">ลำดับ</th>
              <th scope="col" class="py-4">ชื่อสินค้า</th>
              <th scope="col" class="text-end py-4">ราคา (บาท)</th>
              <th scope="col" class="py-4 px-4">รายละเอียด</th>
              <th scope="col" class="text-center py-4">สถานะคลัง</th>
            </tr>
          </thead>
          <tbody class="border-top-0">
            <tr v-for="(product, index) in products" :key="product.id" class="table-row-hover">
              <td class="text-center fw-bold text-muted">{{ index + 1 }}</td>
              <td>
                <span class="fw-bold text-dark fs-6">{{ product.name }}</span>
              </td>
              <td class="text-end">
                <span class="text-primary fw-bold fs-6">{{ formatCurrency(product.price) }}</span>
              </td>
              <td class="text-muted small px-4" style="max-width: 250px;">
                <div class="text-truncate" :title="product.description">
                  {{ product.description || '-' }}
                </div>
              </td>
              <td class="text-center">
                <span class="badge rounded-pill shadow-sm px-3 py-2 fw-bold"
                  :class="product.num > 0 ? 'bg-success bg-gradient' : 'bg-danger bg-gradient'">
                  <span v-if="product.num > 0">✓ {{ product.num }} ชิ้น</span>
                  <span v-else>✕ สินค้าหมด</span>
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="card-footer bg-white border-top py-3 text-end px-4">
        <span class="text-muted">จำนวนรายการทั้งหมด: <span class="badge bg-secondary rounded-pill fs-6">{{
          products.length }}</span> รายการ</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.btn-hover-effect {
  transition: all 0.3s ease;
}

.btn-hover-effect:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(13, 110, 253, 0.2) !important;
}

.btn-hover-effect:active {
  transform: translateY(0);
}

.custom-table thead th {
  font-weight: 700;
  color: #495057;
  letter-spacing: 0.5px;
  border-bottom: 2px solid #e9ecef !important;
  background-color: #f8f9fa;
}

.table-row-hover {
  transition: background-color 0.2s ease;
}

.custom-table tbody tr:hover td {
  background-color: #f1f5fa !important;
}

.custom-table tbody tr:last-child td {
  border-bottom: 0;
}

.badge {
  font-size: 0.85rem;
  letter-spacing: 0.3px;
}
</style>