
waLBerla_link_files_to_builddir( *.prm )
waLBerla_link_files_to_builddir( airfoil* )
waLBerla_link_files_to_builddir( *.blade )
waLBerla_link_files_to_builddir( *.tower )
waLBerla_link_files_to_builddir( *.ctrl )
waLBerla_link_files_to_builddir( *.wd )

waLBerla_generate_target_from_python(
        NAME TurbineApp_cpu_uniform_Generation
        FILE LBMGeneration.py
        OUT_FILES
        waLBerlaWind_KernelInfo.h
        waLBerlaWind_SweepCollection.cpp waLBerlaWind_SweepCollection.h
        waLBerlaWind_StorageSpecification.cpp waLBerlaWind_StorageSpecification.h
        waLBerlaWind_BoundaryCollection.h
        waLBerlaWind_NoSlip.cpp waLBerlaWind_NoSlip.h
        waLBerlaWind_FreeSlip.cpp waLBerlaWind_FreeSlip.h
        waLBerlaWind_WFB.cpp waLBerlaWind_WFB.h
        waLBerlaWind_UniformUBB.cpp waLBerlaWind_UniformUBB.h
        waLBerlaWind_LogLawUBB.cpp waLBerlaWind_LogLawUBB.h
        waLBerlaWind_Outflow.cpp waLBerlaWind_Outflow.h
        waLBerlaWind_DensityPackInfo.cpp waLBerlaWind_DensityPackInfo.h
        waLBerlaWind_VelocityPackInfo.cpp waLBerlaWind_VelocityPackInfo.h
        waLBerlaWind_WelfordOutput.cpp waLBerlaWind_WelfordOutput.h
        waLBerlaWind_SoSResetter.cpp waLBerlaWind_SoSResetter.h
        waLBerlaWind_SoCResetter.cpp waLBerlaWind_SoCResetter.h
        waLBerlaWind_WelfordEddyViscosity.cpp waLBerlaWind_WelfordEddyViscosity.h
        waLBerlaWind_PdfSetter.cpp waLBerlaWind_PdfSetter.h
        waLBerlaWind_MacroGetter.cpp waLBerlaWind_MacroGetter.h
        waLBerlaWind_StrainRateWriter.cpp waLBerlaWind_StrainRateWriter.h
        waLBerlaWind_WelfordStrainRate.cpp waLBerlaWind_WelfordStrainRate.h
        FlowDriverCollection.h
        Drivers.h Drivers.cpp
)

add_executable( TurbineApp_cpu_uniform main.cpp )
target_link_libraries( TurbineApp_cpu_uniform
        PRIVATE walberla::core walberla::blockforest walberla::domain_decomposition walberla::field walberla::lbm
                walberla::timeloop 
                TurbineApp_cpu_uniform_Generation
                domain component turbine_topology force_model
                wind_turbine_core

)
# Added for benchmarking (walberla-rvv-support, docs/notes17; as in GeneratedApp_cpu_staticRefinement): more executables
# of this app, one per variant <streaming pattern>_<instruction set>[+zvl], e.g. aa_none, aa_simd+zvl, aa_rvv.lgcy,
# aa_rvv.our2-vls256-pf128 (LBMGeneration.py reads it; "+zvl" compiles the generated code with -mrvv-vector-bits=zvl, as
# rvv.our2's always is). The target above stays as generated. Run: TurbineApp_cpu_uniform_<variant> <case>.prm
set( WIND_UNIFORM_VARIANTS "" CACHE STRING
     "Variants <streaming pattern>_<instruction set> of TurbineApp_cpu_uniform, one executable each" )

foreach( variant ${WIND_UNIFORM_VARIANTS} )
    set( name TurbineApp_cpu_uniform_${variant} )
    waLBerla_generate_target_from_python(
            NAME ${name}_Generation
            FILE LBMGeneration.py
            CODEGEN_CFG ${variant}
            OUT_FILES
            waLBerlaWind_KernelInfo.h
            waLBerlaWind_SweepCollection.cpp waLBerlaWind_SweepCollection.h
            waLBerlaWind_StorageSpecification.cpp waLBerlaWind_StorageSpecification.h
            waLBerlaWind_BoundaryCollection.h
            waLBerlaWind_NoSlip.cpp waLBerlaWind_NoSlip.h
            waLBerlaWind_FreeSlip.cpp waLBerlaWind_FreeSlip.h
            waLBerlaWind_WFB.cpp waLBerlaWind_WFB.h
            waLBerlaWind_UniformUBB.cpp waLBerlaWind_UniformUBB.h
            waLBerlaWind_LogLawUBB.cpp waLBerlaWind_LogLawUBB.h
            waLBerlaWind_Outflow.cpp waLBerlaWind_Outflow.h
            waLBerlaWind_DensityPackInfo.cpp waLBerlaWind_DensityPackInfo.h
            waLBerlaWind_VelocityPackInfo.cpp waLBerlaWind_VelocityPackInfo.h
            waLBerlaWind_WelfordOutput.cpp waLBerlaWind_WelfordOutput.h
            waLBerlaWind_SoSResetter.cpp waLBerlaWind_SoSResetter.h
            waLBerlaWind_SoCResetter.cpp waLBerlaWind_SoCResetter.h
            waLBerlaWind_WelfordEddyViscosity.cpp waLBerlaWind_WelfordEddyViscosity.h
            waLBerlaWind_PdfSetter.cpp waLBerlaWind_PdfSetter.h
            waLBerlaWind_MacroGetter.cpp waLBerlaWind_MacroGetter.h
            waLBerlaWind_StrainRateWriter.cpp waLBerlaWind_StrainRateWriter.h
            waLBerlaWind_WelfordStrainRate.cpp waLBerlaWind_WelfordStrainRate.h
            FlowDriverCollection.h
            Drivers.h Drivers.cpp
    )
    if( variant MATCHES "_rvv[.]our2-|[+]zvl$" )
        target_compile_options( ${name}_Generation PRIVATE -mrvv-vector-bits=zvl )
    endif()
    if( variant MATCHES "_none([+]|$)" )
        # plain C that stays scalar: the compiler's vectorizer is off for the generated code
        target_compile_options( ${name}_Generation PRIVATE -fno-tree-vectorize -fno-tree-slp-vectorize )
    endif()
    if( variant MATCHES "_simd([+]|$)" )
        # plain C that the compiler vectorizes: -fopenmp-simd makes it read the kernels' "#pragma omp simd"
        # (LBMGeneration.py; no threads, no OpenMP library), -fno-math-errno lets it vectorize loops that call
        # sqrt or pow
        target_compile_options( ${name}_Generation PRIVATE -fopenmp-simd -fno-math-errno )
    endif()
    # a variant's own flags for its generated code, e.g. the -D macros of pystencils' rvv_our2_tune.h
    # (walberla-rvv-support, docs/notes16: bench.py passes WALBERLA_KERNEL_FLAGS_<variant>, a ;-list)
    if( DEFINED WALBERLA_KERNEL_FLAGS_${variant} )
        target_compile_options( ${name}_Generation PRIVATE ${WALBERLA_KERNEL_FLAGS_${variant}} )
    endif()

    add_executable( ${name} main.cpp )
    target_link_libraries( ${name}
            PRIVATE walberla::core walberla::blockforest walberla::domain_decomposition walberla::field walberla::lbm
                    walberla::timeloop
                    ${name}_Generation
                    domain component turbine_topology force_model
                    wind_turbine_core
    )
endforeach()
