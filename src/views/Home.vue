<script>
export default {
  name: 'Home',
  data() {
    return {
      product: {
        name: '',
        price: '',
        description: '',
        num: ''
      }
    };
  },
  methods: {
    async submitForm() {
      try {
        const response = await fetch('http://localhost/vue_final_id/php_api/product.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(this.product)
        });

        if (!response.ok) {
          const errorText = await response.text();
          throw new Error(`HTTP ${response.status}: ${errorText}`);
        }

        const data = await response.json();

        if (data.status === 'ok') {
          alert('บันทึกข้อมูลสินค้าเรียบร้อยแล้ว!');
          this.resetForm();
        } else {
          alert('ไม่สามารถบันทึกข้อมูลได้: ' + (data.message || 'เกิดข้อผิดพลาดไม่ทราบสาเหตุ'));
        }
      } catch (error) {
        console.error('Submission Error Details:', error);
        alert('เกิดข้อผิดพลาดในการเชื่อมต่อ: ' + error.message + '\nกรุณาตรวจสอบ XAMPP และฐานข้อมูลของคุณ');
      }
    },
    resetForm() {
      this.product = {
        name: '',
        price: '',
        description: '',
        num: ''
      };
    }
  }
}
</script>

<template>
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-8 col-md-10">
        <div class="card shadow-lg border-0 rounded-4">
          <div class="card-header bg-primary bg-gradient text-white p-4 border-0">
            <h3 class="mb-0 text-center fw-bold">เพิ่มข้อมูลสินค้า</h3>
            <p class="text-center mb-0 mt-2 text-white-50">กรอกรายละเอียดด้านล่างเพื่อเพิ่มสินค้าใหม่เข้าสู่ระบบ</p>
          </div>

          <div class="card-body p-5 bg-light">
            <form @submit.prevent="submitForm">

              <div class="form-floating mb-4 shadow-sm rounded-3">
                <input type="text" class="form-control border-0" id="name" v-model="product.name"
                  placeholder="ระบุชื่อสินค้า" required>
                <label for="name" class="text-muted fw-bold">ชื่อสินค้า</label>
              </div>

              <div class="row g-4 mb-4">
                <div class="col-md-6">
                  <div class="form-floating shadow-sm rounded-3">
                    <input type="number" step="0.01" class="form-control border-0" id="price"
                      v-model.number="product.price" placeholder="เช่น 199.00" required>
                    <label for="price" class="text-muted fw-bold">ราคา (บาท)</label>
                  </div>
                </div>

                <div class="col-md-6">
                  <div class="form-floating shadow-sm rounded-3">
                    <input type="number" class="form-control border-0" id="num" v-model.number="product.num"
                      placeholder="เช่น 10" required>
                    <label for="num" class="text-muted fw-bold">จำนวนคงเหลือ</label>
                  </div>
                </div>
              </div>

              <div class="form-floating mb-5 shadow-sm rounded-3">
                <textarea class="form-control border-0" id="description" style="height: 120px"
                  v-model="product.description" placeholder="ระบุรายละเอียดสินค้า (ถ้ามี)"></textarea>
                <label for="description" class="text-muted fw-bold">รายละเอียดสินค้า</label>
              </div>

              <div class="d-grid mt-2">
                <button type="submit" class="btn btn-primary btn-lg rounded-pill fw-bold fs-5 btn-hover-effect">
                  บันทึกข้อมูลสินค้า
                </button>
              </div>

            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-header {
  border-top-left-radius: 1rem !important;
  border-top-right-radius: 1rem !important;
}

.form-control:focus {
  box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.15);
  border: 1px solid #0d6efd !important;
}

.form-control {
  background-color: #ffffff;
}

.btn-hover-effect {
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(13, 110, 253, 0.2);
}

.btn-hover-effect:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 15px rgba(13, 110, 253, 0.3);
  background-color: #0b5ed7;
}

.btn-hover-effect:active {
  transform: translateY(1px);
}
</style>