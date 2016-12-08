前一篇查询任意两点间最短路径的函数，功能不完善。现在对该函数进行扩展，支持用户自己输入查询的数据库表，另外进行跨楼层的最短路径规划时，需要查询从A到楼梯口的最短路径和楼梯口到B的最短路径，这些都需要进行最短路径规划的时候能够自己选择数据表。

   最短路径规划的处理步骤，首先要确定用户的出发点和目的地所在的道路，再在相应的道路上确定道路的节点，查找这两个节点之间的最短路径，最后再处理出发点和目的地到道路节点之间的路段。具体过程为：

    （1）查找距离用户出发点最近的道路和该道路的终点T。

    （2）查找距离用户目的地最近的道路和该道路的起点S。

    （3）计算前两步找出的两点之间的最短路径。

    （4）处理出发点和道路终点T以及目的去和道路起点S之间的路段。

代码如下：

    DROP FUNCTION pgr_fromAtoB(tbl varchar,startx float, starty float,endx float,endy float);  
    CREATE OR REPLACE function pgr_fromAtoB(tbl varchar,startx float, starty float,endx float,endy float)     
    returns  geometry as    
    $body$    
    declare    
        v_startLine geometry;--离起点最近的线    
        v_endLine geometry;--离终点最近的线    
            
        v_startTarget integer;--距离起点最近线的终点    
        v_endSource integer;--距离终点最近线的起点    
        
        v_statpoint geometry;--在v_startLine上距离起点最近的点    
        v_endpoint geometry;--在v_endLine上距离终点最近的点    
            
        v_res geometry;--最短路径分析结果    
        
        
        v_perStart float;--v_statpoint在v_res上的百分比    
        v_perEnd float;--v_endpoint在v_res上的百分比    
        
        v_shPath geometry;--最终结果  
        tempnode float;   
    begin       
                
        --查询离起点最近的线    
        execute 'select geom ,target  from ' ||tbl||  
                ' where   
                ST_DWithin(geom,ST_Geometryfromtext(''point('|| startx ||' ' || starty||')''),15)   
                order by ST_Distance(geom,ST_GeometryFromText(''point('|| startx ||' '|| starty ||')''))  limit 1'   
                into v_startLine ,v_startTarget;    
            
        --查询离终点最近的线    
        execute 'select geom,source  from ' ||tbl||  
                ' where ST_DWithin(geom,ST_Geometryfromtext(''point('|| endx || ' ' || endy ||')''),15)   
                order by ST_Distance(geom,ST_GeometryFromText(''point('|| endx ||' ' || endy ||')''))  limit 1'   
                into v_endLine,v_endSource;    
        
        --如果没找到最近的线，就返回null    
        if (v_startLine is null) or (v_endLine is null) then    
            return null;    
        end if ;    
        
        select  ST_ClosestPoint(v_startLine, ST_Geometryfromtext('point('|| startx ||' ' || starty ||')')) into v_statpoint;    
        select  ST_ClosestPoint(v_endLine, ST_GeometryFromText('point('|| endx ||' ' || endy ||')')) into v_endpoint;    
        
            
        --最短路径    
        execute 'SELECT st_linemerge(st_union(b.geom)) ' ||   
        'FROM pgr_kdijkstraPath(    
        ''SELECT gid as id, source, target, length as cost FROM ' || tbl ||''','    
        ||v_startTarget || ', ' ||'array['||v_endSource||'] , false, false    
        ) a, '    
        || tbl || ' b    
        WHERE a.id3=b.gid    
        GROUP by id1    
        ORDER by id1' into v_res ;    
        
        --如果找不到最短路径，就返回null    
        --if(v_res is null) then    
        --    return null;    
        --end if;    
            
        --将v_res,v_startLine,v_endLine进行拼接    
        select  st_linemerge(ST_Union(array[v_res,v_startLine,v_endLine])) into v_res;    
            
        select  ST_Line_Locate_Point(v_res, v_statpoint) into v_perStart;    
        select  ST_Line_Locate_Point(v_res, v_endpoint) into v_perEnd;    
          
        if(v_perStart > v_perEnd) then    
            tempnode =  v_perStart;  
            v_perStart = v_perEnd;  
            v_perEnd = tempnode;  
        end if;  
          
        --截取v_res    
        SELECT ST_Line_SubString(v_res,v_perStart, v_perEnd) into v_shPath;    
             
        return v_shPath;    
        
            
            
    end;    
    $body$    
    LANGUAGE plpgsql VOLATILE STRICT    