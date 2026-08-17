<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>لوحة تحكم أسواق الخير</title>

<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/lucide@latest"></script>

<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">

<script>
tailwind.config = {
    darkMode: "class",
    theme: {
        extend: {
            fontFamily: {
                sans: ["Tajawal", "sans-serif"]
            },
            colors: {
                brand: {
                    50: "#f0fdf4",
                    500: "#22c55e",
                    600: "#16a34a",
                    700: "#15803d"
                }
            }
        }
    }
}
</script>
</head>

<body class="bg-gray-100 dark:bg-gray-900 text-gray-800 dark:text-gray-100 font-sans min-h-screen">

<!-- SIDEBAR -->
<aside class="fixed right-0 top-0 bottom-0 w-64 bg-white dark:bg-gray-800 border-l border-gray-200 dark:border-gray-700 p-6 hidden md:flex flex-col justify-between">

    <div>

        <div class="flex items-center gap-3 mb-10">

            <div class="bg-brand-500 text-white p-3 rounded-2xl">
                <i data-lucide="layout-dashboard"></i>
            </div>

            <h1 class="text-xl font-black">
                لوحة التحكم
            </h1>

        </div>

        <nav class="space-y-2">

            <button
                onclick="showProducts()"
                id="products-tab"
                class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-brand-50 text-brand-600 font-bold">

                <i data-lucide="package"></i>

                المنتجات

            </button>

            <button
                onclick="showAddProduct()"
                id="add-tab"
                class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-500 font-bold hover:bg-gray-100 dark:hover:bg-gray-700">

                <i data-lucide="plus-circle"></i>

                إضافة منتج

            </button>

        </nav>

    </div>

    <button
        onclick="toggleDarkMode()"
        class="w-full py-3 rounded-xl bg-gray-100 dark:bg-gray-700 font-bold">

        🌙 الوضع الداكن

    </button>

</aside>


<!-- MAIN -->
<main class="md:mr-64 min-h-screen pb-20">

    <!-- HEADER -->
    <header class="h-16 bg-white dark:bg-gray-800 border-b dark:border-gray-700 flex items-center justify-between px-5 sticky top-0 z-20">

        <h2 id="page-title" class="text-xl font-black">
            إدارة المنتجات
        </h2>

        <button
            onclick="toggleDarkMode()"
            class="md:hidden p-2 rounded-xl bg-gray-100 dark:bg-gray-700">

            🌙

        </button>

    </header>


    <!-- PRODUCTS -->
    <section id="products-section" class="p-4 md:p-6">

        <div class="flex justify-between items-center mb-5">

            <div>

                <h2 class="text-xl font-black">
                    المنتجات
                </h2>

                <p class="text-sm text-gray-500">
                    المنتجات المتصلة بمتجر أسواق الخير
                </p>

            </div>

            <button
                onclick="showAddProduct()"
                class="bg-brand-600 text-white px-4 py-3 rounded-xl font-bold flex items-center gap-2">

                <i data-lucide="plus"></i>

                إضافة

            </button>

        </div>


        <!-- LOADING -->
        <div
            id="loading"
            class="bg-white dark:bg-gray-800 rounded-2xl p-10 text-center">

            <p class="font-bold">
                جاري تحميل المنتجات...
            </p>

        </div>


        <!-- ERROR -->
        <div
            id="error"
            class="hidden bg-red-50 text-red-700 border border-red-200 rounded-2xl p-4 mb-5">
        </div>


        <!-- COUNT -->
        <div
            id="count-box"
            class="hidden bg-white dark:bg-gray-800 rounded-2xl p-4 mb-5">

            عدد المنتجات:
            <span id="count" class="text-brand-600 font-black">
                0
            </span>

        </div>


        <!-- PRODUCTS LIST -->
        <div
            id="products-list"
            class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
        </div>

    </section>


    <!-- ADD PRODUCT -->
    <section
        id="add-section"
        class="hidden p-4 md:p-6 max-w-xl mx-auto">

        <div class="bg-white dark:bg-gray-800 rounded-3xl p-6 shadow-sm">

            <h2 class="text-2xl font-black mb-6">
                إضافة منتج جديد
            </h2>


            <form onsubmit="addProduct(event)" class="space-y-5">

                <!-- NAME -->
                <div>

                    <label class="font-bold text-sm">
                        اسم المنتج
                    </label>

                    <input
                        id="name"
                        type="text"
                        required
                        placeholder="مثال: حليب كامل الدسم"
                        class="w-full mt-2 p-3 rounded-xl border bg-gray-50 dark:bg-gray-700 dark:border-gray-600 outline-none">

                </div>


                <!-- DESCRIPTION -->
                <div>

                    <label class="font-bold text-sm">
                        وصف المنتج
                    </label>

                    <textarea
                        id="description"
                        rows="3"
                        placeholder="وصف المنتج"
                        class="w-full mt-2 p-3 rounded-xl border bg-gray-50 dark:bg-gray-700 dark:border-gray-600 outline-none"></textarea>

                </div>


                <!-- PRICE -->
                <div>

                    <label class="font-bold text-sm">
                        السعر
                    </label>

                    <input
                        id="price"
                        type="number"
                        min="0"
                        step="0.01"
                        required
                        placeholder="40"
                        class="w-full mt-2 p-3 rounded-xl border bg-gray-50 dark:bg-gray-700 dark:border-gray-600 outline-none">

                </div>


                <!-- IMAGE -->
                <div>

                    <label class="font-bold text-sm">
                        رابط صورة المنتج
                    </label>

                    <input
                        id="image"
                        type="url"
                        required
                        placeholder="https://..."
                        class="w-full mt-2 p-3 rounded-xl border bg-gray-50 dark:bg-gray-700 dark:border-gray-600 outline-none">

                </div>


                <!-- PREVIEW -->
                <img
                    id="preview"
                    class="hidden w-full h-48 object-cover rounded-2xl">


                <!-- SAVE -->
                <button
                    id="save-button"
                    type="submit"
                    class="w-full bg-brand-600 hover:bg-brand-700 text-white py-4 rounded-xl font-bold">

                    💾 حفظ ونشر المنتج

                </button>

            </form>

        </div>

    </section>

</main>


<!-- MOBILE NAV -->
<div class="md:hidden fixed bottom-0 left-0 right-0 h-16 bg-white dark:bg-gray-800 border-t dark:border-gray-700 flex justify-around items-center z-30">

    <button
        onclick="showProducts()"
        class="flex flex-col items-center text-brand-600">

        <i data-lucide="package"></i>

        <span class="text-xs">
            المنتجات
        </span>

    </button>

    <button
        onclick="showAddProduct()"
        class="flex flex-col items-center text-gray-500">

        <i data-lucide="plus-circle"></i>

        <span class="text-xs">
            إضافة
        </span>

    </button>

</div>


<script>

/* =========================================
   SUPABASE
========================================= */

const SUPABASE_URL =
"https://neloaiilvuyicvydzuwo.supabase.co";


/*
=================================================
ضع الـ Publishable Key هنا
=================================================
*/

const SUPABASE_KEY =
"ضع_مفتاحك_هنا";


/* =========================================
   PRODUCTS
========================================= */

let products = [];


/* =========================================
   LOAD PRODUCTS
========================================= */

async function loadProducts() {

    const loading =
        document.getElementById("loading");

    const error =
        document.getElementById("error");

    const countBox =
        document.getElementById("count-box");


    loading.classList.remove("hidden");

    error.classList.add("hidden");

    try {

        const response = await fetch(
            `${SUPABASE_URL}/rest/v1/products?select=*&order=created_at.desc`,
            {
                headers: {
                    "apikey": SUPABASE_KEY,
                    "Authorization":
                        `Bearer ${SUPABASE_KEY}`
                }
            }
        );


        if (!response.ok) {

            const text =
                await response.text();

            throw new Error(
                `Supabase ${response.status}: ${text}`
            );

        }


        products =
            await response.json();


        document.getElementById("count").innerText =
            products.length;

        countBox.classList.remove("hidden");


        renderProducts();


    } catch (err) {

        error.innerHTML = `
            <b>حدث خطأ</b>
            <br>
            <small>${escapeHtml(err.message)}</small>
        `;

        error.classList.remove("hidden");

    } finally {

        loading.classList.add("hidden");

    }

}


/* =========================================
   RENDER
========================================= */

function renderProducts() {

    const container =
        document.getElementById("products-list");


    if (!products.length) {

        container.innerHTML = `
            <div class="col-span-full bg-white dark:bg-gray-800 rounded-2xl p-10 text-center">

                <div class="text-4xl mb-3">
                    📦
                </div>

                <h3 class="font-black">
                    لا توجد منتجات
                </h3>

                <p class="text-gray-500 text-sm mt-1">
                    أضف أول منتج من قسم إضافة منتج.
                </p>

            </div>
        `;

        return;

    }


    container.innerHTML =
        products.map(product => `

        <div class="bg-white dark:bg-gray-800 rounded-2xl overflow-hidden shadow-sm border dark:border-gray-700">

            <img
                src="${escapeHtml(product.image)}"
                class="w-full h-48 object-cover"
                onerror="this.src='https://via.placeholder.com/500'">


            <div class="p-4">

                <h3 class="font-black text-lg">
                    ${escapeHtml(product.name)}
                </h3>


                ${
                    product.description
                    ?
                    `<p class="text-sm text-gray-500 mt-1">
                        ${escapeHtml(product.description)}
                    </p>`
                    :
                    ""
                }


                <div class="flex justify-between items-center mt-4">

                    <span class="text-brand-600 font-black text-lg">
                        ${Number(product.price)} ج.م
                    </span>


                    <button
                        onclick="deleteProduct('${product.id}')"
                        class="bg-red-50 text-red-600 p-3 rounded-xl hover:bg-red-100">

                        <i data-lucide="trash-2"></i>

                    </button>

                </div>

            </div>

        </div>

        `).join("");


    lucide.createIcons();

}


/* =========================================
   ADD PRODUCT
========================================= */

async function addProduct(event) {

    event.preventDefault();


    const name =
        document.getElementById("name")
        .value.trim();


    const description =
        document.getElementById("description")
        .value.trim();


    const price =
        Number(
            document.getElementById("price").value
        );


    const image =
        document.getElementById("image")
        .value.trim();


    const button =
        document.getElementById("save-button");


    button.disabled = true;

    button.innerText =
        "جاري الحفظ...";


    try {

        const response =
            await fetch(
                `${SUPABASE_URL}/rest/v1/products`,
                {
                    method: "POST",

                    headers: {
                        "apikey": SUPABASE_KEY,

                        "Authorization":
                            `Bearer ${SUPABASE_KEY}`,

                        "Content-Type":
                            "application/json",

                        "Prefer":
                            "return=representation"
                    },

                    body: JSON.stringify({
                        name,
                        description,
                        price,
                        image
                    })
                }
            );


        if (!response.ok) {

            const text =
                await response.text();

            throw new Error(
                `Supabase ${response.status}: ${text}`
            );

        }


        alert(
            "تم نشر المنتج بنجاح ✅"
        );


        event.target.reset();


        showProducts();


        await loadProducts();


    } catch (err) {

        alert(
            "فشل إضافة المنتج:\n\n" +
            err.message
        );

    } finally {

        button.disabled = false;

        button.innerText =
            "💾 حفظ ونشر المنتج";

    }

}


/* =========================================
   DELETE PRODUCT
========================================= */

async function deleteProduct(id) {

    const product =
        products.find(
            p => String(p.id) === String(id)
        );


    if (!product) return;


    if (
        !confirm(
            `هل تريد حذف "${product.name}"؟`
        )
    ) {
        return;
    }


    try {

        const response =
            await fetch(
                `${SUPABASE_URL}/rest/v1/products?id=eq.${encodeURIComponent(id)}`,
                {
                    method: "DELETE",

                    headers: {
                        "apikey": SUPABASE_KEY,

                        "Authorization":
                            `Bearer ${SUPABASE_KEY}`
                    }
                }
            );


        if (!response.ok) {

            const text =
                await response.text();

            throw new Error(
                `Supabase ${response.status}: ${text}`
            );

        }


        alert(
            "تم حذف المنتج ✅"
        );


        await loadProducts();


    } catch (err) {

        alert(
            "فشل حذف المنتج:\n\n" +
            err.message
        );

    }

}


/* =========================================
   IMAGE PREVIEW
========================================= */

document
.getElementById("image")
.addEventListener("input", function() {

    const preview =
        document.getElementById("preview");


    if (this.value.trim()) {

        preview.src =
            this.value.trim();

        preview.classList.remove(
            "hidden"
        );

    } else {

        preview.classList.add(
            "hidden"
        );

    }

});


/* =========================================
   NAVIGATION
========================================= */

function showProducts() {

    document
        .getElementById("products-section")
        .classList.remove("hidden");


    document
        .getElementById("add-section")
        .classList.add("hidden");


    document
        .getElementById("page-title")
        .innerText =
        "إدارة المنتجات";


    loadProducts();

}


function showAddProduct() {

    document
        .getElementById("products-section")
        .classList.add("hidden");


    document
        .getElementById("add-section")
        .classList.remove("hidden");


    document
        .getElementById("page-title")
        .innerText =
        "إضافة منتج جديد";

}


/* =========================================
   DARK MODE
========================================= */

function toggleDarkMode() {

    document.documentElement
        .classList.toggle("dark");

}


/* =========================================
   ESCAPE HTML
========================================= */

function escapeHtml(value) {

    return String(value ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");

}


/* =========================================
   START
========================================= */

lucide.createIcons();

loadProducts();

</script>

</body>
</html>
