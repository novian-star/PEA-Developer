<script setup>
import { ref } from 'vue';

// ประกาศตัวแปรสำหรับเก็บรายการสินค้า
const items = ref([
	{
		id: 1,
		name: 'Item 1',
	},
	{
		id: 2,
		name: 'Item 2',
	},
	{
		id: 3,
		name: 'Item 3',
	},
]);

// ประกาศตัวแปรสำหรับเก็บชื่อสินค้าที่จะเพิ่ม
const newItemName = ref('');

// ฟังก์ชันสำหรับเพิ่มรายการสินค้าใหม่ จากตัวแปร `newItemName`
function createItem() {
	// ตรวจสอบว่าชื่อสินค้าไม่ว่างเปล่า
	if (newItemName.value.trim() === '') return;

	// สร้างวัตถุรายการสินค้าใหม่
	const newItem = {
		// สร้าง id ใหม่โดยใช้ crypto.randomUUID()
		id: crypto.randomUUID(),
		// ใช้ชื่อสินค้าที่กรอกจากฟอร์ม
		name: newItemName.value.trim(),
	};

	// เพิ่มรายการสินค้าใหม่ลงในอาเรย์ items
	items.value.push(newItem);

	// ล้างค่าชื่อสินค้าหลังจากเพิ่มแล้ว
	newItemName.value = '';
}

// ฟังก์ชันสำหรับลบรายการสินค้า โดยลบตาม id
function deleteItem(id) {
	items.value = items.value.filter((item) => item.id !== id);
}
</script>

<template>
	<div>
		<!-- ฟอร์มสำหรับเพิ่มรายการสินค้าใหม่ -->
		<form @submit.prevent="createItem">
			<!-- ช่องกรอกชื่อสินค้า -->
			<input v-model="newItemName" name="name" type="text" />
			<!-- ปุ่มสำหรับส่งฟอร์ม -->
			<button type="submit">Add Item</button>
		</form>
		<!-- แสดงรายการสินค้า -->
		<ul>
			<!-- วนลูปแสดงรายการสินค้าแต่ละรายการ -->
			<li v-for="item in items" :key="item.id">
				<!-- แสดงชื่อสินค้า -->
				<span>{{ item.name }}</span>
				<!-- ปุ่มสำหรับลบรายการสินค้า -->
				<button @click="deleteItem(item.id)">Delete</button>
			</li>
		</ul>
	</div>
</template>

<style scoped></style>
