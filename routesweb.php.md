<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\CategoriesController;
Use App\Http\Controllers\ProductController;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

//Categories Routes
Route:: get ('/category', [CategoriesController::class, 'index'])->name('category.index'); //Form tambah kategori
Route:: get ('/category/create', [CategoriesController::class, 'create'])->name('category.create'); //Simpan kategori baru
Route:: post ('/category', [CategoriesController::class, 'store'])->name('category.store'); //form edit kategori
Route:: get ('/category/{id}/edit', [CategoriesController::class, 'edit'])->name('category.edit'); //Update kategori
Route:: put ('/category/{id}', [CategoriesController::class, 'update'])->name('category.update'); //Hapus Kategori
Route:: delete ('/category/{id}', [CategoriesController::class, 'destroy'])->name('category.destroy');

//Tampilkan Semua Customer
Route::get('/customer', [CustumerController::class,'index'])->name('custumer.index');
//Form tambah Customer
Route::get('/customer/create',[CustumerController::class,'create'])->name('custumer.create');
//Simpan Customer
Route::post('customer', [CustumerController::class,'store'])->name('custumer.store');
//Form Edit Customer
Route::get('customer/{id}/edit', [CustumerController::class,'edit'])->name('custumer.edit');
//Update custumer
Route::put('customer/{id}', [CustumerController::class,'update'])->name('custumer.update');
//hapus Customer
Route::delete('customer/{id}', [CustumerController::class,'destroy'])->name('custumer.destroy');

//Product Route
Route::get('/products',[ProductController::class,'index'])->name('products.index');
//Form tambah Customer
Route::get('/products/create',[ProductController::class,'create'])->name('products.create');
//Simpan Customer
Route::post('products', [ProductController::class,'store'])->name('products.store');
//Form Edit Customer
Route::get('products/{id}/edit', [ProductController::class,'edit'])->name('products.edit');
//Update custumer
Route::put('products{id}', [ProductController::class,'update'])->name('products.update');
//hapus Customer
Route::delete('products/{id}', [ProductController::class,'destroy'])->name('products.destroy');