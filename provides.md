<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class product extends Model
{
    protected $table = 'products';
    protected $primaryKey = 'product_id';
    protected $fillable =[
        'name',
        'description',
        'price',
        'stock',
        'image',
        'status',
        'categorie_id'
    ];

public function Categories()
{
   return $this->belongsTo(categories::class,'categorie_id');
}
    
}
