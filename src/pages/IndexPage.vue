<template>
  <q-page class="row items-center justify-evenly">
    <q-btn label="Fetch Document" @click="fetchDocument" />
  </q-page>
</template>

<script setup lang="ts">
import { getDocs, getDoc, doc, collection } from 'firebase/firestore';
import { db } from 'boot/firebase';

async function fetchDocument() {
  // Replace 'test-collection' and 'test-doc' with your actual collection and document IDs.
  // Ensure you have a document at this path in your Firestore database.
  // For this example to work, create a collection named 'test-collection'
  // and a document with the ID 'test-doc' in your Firestore.
  // The document can have any data, for example a field 'name' with value 'test'.

  const docRef = doc(db, 'test-collection', 'test-doc');
  console.log("await getDoc(docRef)");
  const docSnap = await getDoc(docRef);
  console.log('zzyzx docSnap.toJSON():', docSnap.toJSON());

  const queryRef = collection(db, 'test-collection');
  console.log("await getDocs(queryRef)");
  const querySnap = await getDocs(queryRef);
  console.log('zzyzx querySnap.toJSON():', querySnap.toJSON());
}
</script>
