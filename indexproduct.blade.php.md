<h3>Product</h3>
<table border="1">
    <thead>
        <tr>
            <th>no</th>
            <th>product name</th>
            <th>category</th>
            <th>price</th>
            <th>stock</th>
            <th>status</th>
            <th>image</th>
            <th>
                <a href="{{ route('products.create')}}">+ Create Category</a>
            </th>
        </tr>
    </thead>
    <tbody>
        @foreach ($products as $v )
        <tr>
            <td>{{$loop->iteration}}</td>
            <td>{{$v->name}}</td>
            <th>{{$v->categories->name?? '-'}}</th>
            <td>{{number_format($v->price, 0,',', '.')}}</td>
            <td>{{$v->stock}}</td>
            <td>{{ucfirst($v->status)}}</td>
            <td>
                @if ($v->image)
                <img src="{{ asset('storage/'.$v->image) }} width="100">
                @else
                -
                @endif
            </td>   
            <td>

                <form action="" method="POST" style="display: inline">
                {{ csrf_field() }}
                @method('DELETE')
                <a href="">Edit</a>
                <button type="submit" onclick="return confirm('are you sure to delete?')">
                    Delete
                    </button>
                </form>
            </td>
        </tr>
        @endforeach
    </tbody>
</table>