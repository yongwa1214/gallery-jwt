<script setup>
import { reactive, onMounted} from "vue";
import { useRouter } from "vue-router";
import { addProduct } from "@/services/itemService";

const state = reactive({
  data: {
    name: ''
  , price: 0
  , discountPer: 0
  }
  ,img: null
})


//파일 선택시
const handleFileSelected = e => {
    const file = e.target.files[0];
    console.log('file:', file);
    state.img = file;
}


//파일은 무조건 폼데이터로 날려야함
const submit = async () => {
  const formData = new FormData();
  //여기서 img로 보냈기 때문에 백엔드도 requestpart muliti~~ >>img<<로 맞춰야함 
  formData.append('img', state.img);

  // 파일과 데이터를 함께 보낼때 state.data로 올리면 안된다(아래 new Blob~~~로 올려야함)
  // 사유: 방식이 완전히 달라져서.
  formData.append('data', new Blob([JSON.stringify(state.data)],{type: 'application/json'}));
  const res = await addProduct(formData);
  console.log('res:', res)

  if(res === undefined || res !==200){
    alert('에러')
    return;
  }
  router.push('/')

}


</script>

<template>
  <form class="forder-form" @submit.prevent="submit">
    <div class="container">
      <div class="py-5 text-center">
        <div class="h4">
          <b>상품 등록</b>
        </div>
      </div>

      <div>
        <div class="h5 mb-3">
          <b>상품 정보</b>
        </div>


        <div class="row g-3">
            <div class="col-12">
              <label for="name" class="form-label">상품명</label>
              <input type="text" class="form-control p-3"  id="name" v-model="state.data.name"/>
            </div>

            <div class="col-12">
              <label for="price" class="form-label">가격</label>
              <input type="number" class="form-control p-3"  id="price" v-model="state.data.price"/>
            </div>

            <div class="col-12">
              <label for="discount" class="form-label">할인율</label>
              <input type="number" class="form-control p-3"  id="discount" v-model="state.data.discount"/>
            </div>

            <!-- 파일 업로드 -->
            <div class="col-12 pt-1">
              <label for="form-label" class="form-label">이미지</label>
              <input type="file" id="img" hidden class="form-control p-3" accept="image/*" @change="handleFileSelected"/>
              <div>
                <label for="img"> 파일 선택</label>
              </div>
            
            </div>
          </div>
      </div>
      <button type="submit" class="w-100 btn btn-primary py-4 mt-4"> 등록 </button>
    </div>
  </form>

</template>

<style scoped>

</style>